<template>
  <!-- Fill available parent space -->
  <div class="fit relative-position">
    <div ref="host" class="absolute-full"></div>
  </div>
</template>

<script setup>
import { onMounted, onBeforeUnmount, ref, watch, computed } from 'vue'
import * as THREE from 'three'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'

/**
 * FactoryFloor3D.vue (Quasar + Three.js)
 * Renders a 3D floor and machines from JSON rectangles (absolute or normalized).
 *
 * Props:
 * - machines: Array of rects ({ id, x,y,width,height } OR normalized x_norm,y_norm,w_norm,h_norm)
 * - layoutWidth, layoutHeight: base layout size used for mapping
 * - scale: world units per layout unit
 * - floorThickness, machineHeight, background, floorColor
 * - statusMap: { id -> 'running'|'stopped'|'error'|'unknown' }
 * - blinkIds: [id]
 * - floorTextureUrl: optional texture for the floor
 *
 * Events:
 * - mesh-click: { id, status }
 */

const props = defineProps({
  machines: { type: Array, default: () => [] },
  layoutWidth: { type: Number, default: 2048 },
  layoutHeight: { type: Number, default: 1024 },
  scale: { type: Number, default: 1 },
  floorThickness: { type: Number, default: 2 },
  machineHeight: { type: Number, default: 20 },
  background: { type: Number, default: 0xf6f7f9 },
  floorColor: { type: Number, default: 0xE1E4E8 },
  statusMap: { type: Object, default: () => ({}) },
  blinkIds: { type: Array, default: () => [] },
  floorTextureUrl: { type: String, default: '' }
})

const emit = defineEmits(['mesh-click'])

// DOM
const host = ref(null)

// three.js objects
let renderer
let scene
let camera
let controls
let floorMesh
let animationId
let resizeObserver

const machineGroup = new THREE.Group()
const machineIndex = new Map() // id -> Mesh

// helpers
function colorForStatus(status) {
  switch (status) {
    case 'running': return 0x2ecc71
    case 'stopped': return 0x95a5a6
    case 'error': return 0xe74c3c
    default: return 0x3498db
  }
}

function layoutToWorldTopLeft(x, y) {
  const SCALE = props.scale
  const worldX = (x - props.layoutWidth / 2) * SCALE
  const worldZ = (props.layoutHeight / 2 - y) * SCALE // invert Y
  return { x: worldX, z: worldZ }
}

function makeFloor() {
  const SCALE = props.scale
  const floorW = props.layoutWidth * SCALE
  const floorH = props.layoutHeight * SCALE

  const geo = new THREE.BoxGeometry(floorW, props.floorThickness, floorH)
  const mat = new THREE.MeshStandardMaterial({ color: props.floorColor, metalness: 0, roughness: 1 })
  const mesh = new THREE.Mesh(geo, mat)
  mesh.position.set(0, -props.floorThickness / 2, 0)

  if (props.floorTextureUrl) {
    const loader = new THREE.TextureLoader()
    loader.load(props.floorTextureUrl, (tex) => {
      tex.wrapS = tex.wrapT = THREE.ClampToEdgeWrapping
      tex.anisotropy = Math.min(16, renderer.capabilities.getMaxAnisotropy?.() || 1)
      mat.map = tex
      mat.needsUpdate = true
    })
  }

  return mesh
}

function buildMachineMesh(rect) {
  const SCALE = props.scale
  const sizeX = Math.max(1, rect.width * SCALE)
  const sizeZ = Math.max(1, rect.height * SCALE)
  const geo = new THREE.BoxGeometry(sizeX, props.machineHeight, sizeZ)

  const status = props.statusMap[rect.id] ?? 'unknown'
  const mat = new THREE.MeshStandardMaterial({
    color: colorForStatus(status), roughness: 0.7, metalness: 0.1, transparent: true, opacity: 1
  })

  const mesh = new THREE.Mesh(geo, mat)
  const { x: wx, z: wz } = layoutToWorldTopLeft(rect.x + rect.width / 2, rect.y + rect.height / 2)
  mesh.position.set(wx, props.machineHeight / 2, wz)
  mesh.name = rect.id
  mesh.userData = { id: rect.id, rect: { ...rect }, status }
  return mesh
}

function normalizeRect(m) {
  const hasNorm = [m.x_norm, m.y_norm, m.w_norm, m.h_norm].every(v => typeof v === 'number')
  if (hasNorm) {
    return {
      id: m.id,
      x: m.x_norm * props.layoutWidth,
      y: m.y_norm * props.layoutHeight,
      width: m.w_norm * props.layoutWidth,
      height: m.h_norm * props.layoutHeight
    }
  }
  return { id: m.id, x: m.x, y: m.y, width: m.width, height: m.height }
}

function rebuildMachines() {
  machineGroup.clear()
  machineIndex.clear()

  const rects = (props.machines || []).map(normalizeRect)
  rects.forEach(r => {
    if (!r || !isFinite(r.x) || !isFinite(r.y) || !isFinite(r.width) || !isFinite(r.height)) return
    const mesh = buildMachineMesh(r)
    machineGroup.add(mesh)
    machineIndex.set(r.id, mesh)
  })
}

function updateStatuses() {
  machineIndex.forEach((mesh, id) => {
    const newStatus = props.statusMap[id] ?? 'unknown'
    mesh.userData.status = newStatus
    mesh.material.color.setHex(colorForStatus(newStatus))
    // reset opacity if not blinking
    if (newStatus !== 'error' && !props.blinkIds.includes(id)) {
      mesh.material.opacity = 1
    }
  })
}

// Raycasting for clicks
const raycaster = new THREE.Raycaster()
const mouse = new THREE.Vector2()

function onPointerDown(e) {
  const rect = renderer.domElement.getBoundingClientRect()
  const x = ((e.clientX - rect.left) / rect.width) * 2 - 1
  const y = -((e.clientY - rect.top) / rect.height) * 2 + 1
  mouse.set(x, y)
  raycaster.setFromCamera(mouse, camera)

  const intersects = raycaster.intersectObjects(machineGroup.children, false)
  if (intersects.length) {
    const obj = intersects[0].object
    const world = obj.position.clone()
    const ndc = world.clone().project(camera)
    const sx = (ndc.x + 1) / 2 * rect.width + rect.left
    const sy = (1 - (ndc.y + 1) / 2) * rect.height + rect.top

    emit('mesh-click', {
      id: obj.userData.id,
      status: obj.userData.status,
      clientX: e.clientX,
      clientY: e.clientY,
      screen: { x: sx, y: sy },
      world: { x: world.x, y: world.y, z: world.z }
    })
  } else {
    // click on empty floor/space → ask parent to hide any open popup
    emit('background-click', { clientX: e.clientX, clientY: e.clientY })
  }
}

// Animation loop
let t = 0
function loop() {
  animationId = requestAnimationFrame(loop)
  t += 0.03

  machineIndex.forEach((mesh, id) => {
    const shouldBlink = (mesh.userData.status === 'error') || props.blinkIds.includes(id)
    if (shouldBlink) {
      const blink = (Math.sin(t * 4) + 1) / 2 // 0..1
      mesh.material.opacity = 0.6 + 0.4 * blink
    } else if (mesh.material.opacity !== 1) {
      mesh.material.opacity = 1
    }
  })

  controls.update()
  renderer.render(scene, camera)
}

function onResize() {
  if (!renderer || !camera || !host.value) return
  const el = host.value
  const w = Math.max(el.clientWidth, 1)
  const h = Math.max(el.clientHeight, 1)
  camera.aspect = w / h
  camera.updateProjectionMatrix()
  renderer.setSize(w, h)
}

onMounted(() => {
  const el = host.value
  if (!el) return

  renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true })
  renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2))
  renderer.setSize(el.clientWidth, el.clientHeight)
  el.appendChild(renderer.domElement)

  scene = new THREE.Scene()
  scene.background = new THREE.Color(props.background)

  camera = new THREE.PerspectiveCamera(60, Math.max(el.clientWidth, 1) / Math.max(el.clientHeight, 1), 0.1, 5000)
  const major = Math.max(props.layoutWidth, props.layoutHeight) * props.scale
  camera.position.set(0, major * 0.6, major * 0.9)

  controls = new OrbitControls(camera, renderer.domElement)
  controls.enableDamping = true
  controls.target.set(0, 0, 0)

  const amb = new THREE.AmbientLight(0xffffff, 0.6)
  scene.add(amb)
  const dir = new THREE.DirectionalLight(0xffffff, 0.9)
  dir.position.set(300, 400, 200)
  scene.add(dir)

  floorMesh = makeFloor()
  scene.add(floorMesh)

  scene.add(machineGroup)
  rebuildMachines()
  updateStatuses()

  renderer.domElement.addEventListener('pointerdown', onPointerDown)
  window.addEventListener('resize', onResize)

  resizeObserver = new ResizeObserver((entries) => {
    for (const entry of entries) {
      const { width, height } = entry.contentRect
      if (width > 0 && height > 0) {
        camera.aspect = width / height
        camera.updateProjectionMatrix()
        renderer.setSize(width, height)
      }
    }
  })
  resizeObserver.observe(el)

  loop()
})

onBeforeUnmount(() => {
  cancelAnimationFrame(animationId)
  window.removeEventListener('resize', onResize)
  renderer?.domElement?.removeEventListener('pointerdown', onPointerDown)
  resizeObserver?.disconnect?.()
  controls?.dispose?.()
  renderer?.dispose?.()
  machineIndex.clear()
})

// reactive updates
watch(() => props.machines, () => {
  rebuildMachines()
  updateStatuses()
}, { deep: true })

watch(() => props.statusMap, () => {
  updateStatuses()
}, { deep: true })

// public API
defineExpose({
  /** programmatically update a machine status */
  setStatus(id, status) {
    const mesh = machineIndex.get(id)
    if (!mesh) return
    mesh.userData.status = status
    mesh.material.color.setHex(colorForStatus(status))
  },
  /** fly camera to focus a machine */
  focus(id) {
    const mesh = machineIndex.get(id)
    if (!mesh) return
    const target = mesh.position.clone()
    controls.target.copy(target)
    camera.position.set(target.x + 80, target.y + 80, target.z + 120)
  },
  /** snapshot current canvas */
  snapshot() {
    return renderer?.domElement?.toDataURL?.('image/png')
  },
  /** get the world position (center) of a machine by id */
  getMachineWorldPosition(id) {
    const mesh = machineIndex.get(id)
    if (!mesh) return null
    const p = mesh.position.clone()
    return { x: p.x, y: p.y, z: p.z }
  },
  /** project a world position to screen (page) coordinates */
  projectWorldToScreen(world) {
    if (!renderer || !camera || !host.value || !world) return null
    const rect = renderer.domElement.getBoundingClientRect()
    const v = new THREE.Vector3(world.x, world.y, world.z).project(camera)
    const sx = (v.x + 1) / 2 * rect.width + rect.left
    const sy = (1 - (v.y + 1) / 2) * rect.height + rect.top
    return { x: sx, y: sy }
  },
  /** convenience: screen position of a machine by id */
  getMachineScreenPosition(id) {
    const w = this.getMachineWorldPosition(id)
    return this.projectWorldToScreen(w)
  }
})
</script>

<style scoped>
/* No extra styles needed since we use Quasar's layout classes */
</style>
