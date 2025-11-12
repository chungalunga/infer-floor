<template>
  <q-page class="bg-dark page">
    <div class="toolbar row items-center justify-between q-pa-sm">
      <div class="text-subtitle1 text-grey-3">Superba Heat Setting Line (Three.js)</div>
      <div class="row items-center q-gutter-sm">
        <q-btn dense flat icon="refresh" @click="resetView" label="Reset view" />
      </div>
    </div>
    <div ref="canvasWrap" class="canvas-wrap"></div>
  </q-page>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import * as THREE from 'three'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'

const canvasWrap = ref(null)

let renderer, scene, camera, controls, frameId

// ---- MATERIALS ----
const mat = {
  floor: new THREE.MeshStandardMaterial({ color: 0x696d70, metalness: 0.1, roughness: 0.85 }),
  steelDark: new THREE.MeshStandardMaterial({ color: 0x181a1b, metalness: 0.8, roughness: 0.35 }),
  steelMid: new THREE.MeshStandardMaterial({ color: 0x9aa3a9, metalness: 0.8, roughness: 0.35 }),
  alu: new THREE.MeshStandardMaterial({ color: 0xbcc2c7, metalness: 0.9, roughness: 0.25 }),
  paintRed: new THREE.MeshStandardMaterial({ color: 0xc0392b, metalness: 0.5, roughness: 0.45 }),
  paintGrey: new THREE.MeshStandardMaterial({ color: 0x727b84, metalness: 0.3, roughness: 0.7 }),
  belt: new THREE.MeshStandardMaterial({ color: 0x303233, metalness: 0.1, roughness: 0.9 }),
  glass: new THREE.MeshPhysicalMaterial({ color: 0xaec7d3, metalness: 0, roughness: 0.05, transmission: 0.5, transparent: true })
}

// ---- CREEL / STANDS (shorter) ----
function buildCreel({
  length = 6,     // meters
  width = 1.2,
  depth = 0.55,
  height = 2.1,
  racks = 10,    // fewer than before
  shelves = 4,
  post = 0.05, beam = 0.04, gap = 0.06
} = {}) {
  const group = new THREE.Group()
  const rackWidth = length / racks - gap
  const postGeo = new THREE.BoxGeometry(post, height, post)
  const beamHGeo = new THREE.BoxGeometry(rackWidth - post * 2, beam, post)
  const beamDGeo = new THREE.BoxGeometry(post, beam, depth - post * 2)
  const shelfGeo = new THREE.BoxGeometry(rackWidth - post * 2, beam * 1.2, depth - post * 2)

  const posts = new THREE.InstancedMesh(postGeo, mat.steelDark, racks * 4)
  const beamsH = new THREE.InstancedMesh(beamHGeo, mat.steelDark, racks * (shelves + 1) * 2)
  const beamsD = new THREE.InstancedMesh(beamDGeo, mat.steelDark, racks * (shelves + 1) * 2)
  const shelfInst = new THREE.InstancedMesh(shelfGeo, mat.alu, racks * shelves)
  posts.castShadow = beamsH.castShadow = beamsD.castShadow = shelfInst.castShadow = true

  let p = 0, bh = 0, bd = 0, s = 0
  const y0 = height / 2
  const m = new THREE.Matrix4()
  let xCursor = 0

  for (let i = 0; i < racks; i++) {
    const xBase = xCursor
    xCursor += rackWidth + gap

    const corners = [
      [xBase + post / 2, y0, -depth / 2 + post / 2],
      [xBase + rackWidth - post / 2, y0, -depth / 2 + post / 2],
      [xBase + post / 2, y0, depth / 2 - post / 2],
      [xBase + rackWidth - post / 2, y0, depth / 2 - post / 2],
    ]
    for (const [x, y, z] of corners) {
      m.compose(new THREE.Vector3(x, y, z), new THREE.Quaternion(), new THREE.Vector3(1, 1, 1))
      posts.setMatrixAt(p++, m)
    }

    for (let level = 0; level <= shelves; level++) {
      const y = (level / shelves) * (height - beam) + beam / 2
      for (const z of [-depth / 2 + post / 2, depth / 2 - post / 2]) {
        m.compose(new THREE.Vector3(xBase + rackWidth / 2, y, z), new THREE.Quaternion(), new THREE.Vector3(1, 1, 1))
        beamsH.setMatrixAt(bh++, m)
      }
      for (const x of [xBase + post / 2, xBase + rackWidth - post / 2]) {
        m.compose(new THREE.Vector3(x, y, 0), new THREE.Quaternion(), new THREE.Vector3(1, 1, 1))
        beamsD.setMatrixAt(bd++, m)
      }
      if (level < shelves) {
        m.compose(new THREE.Vector3(xBase + rackWidth / 2, y, 0), new THREE.Quaternion(), new THREE.Vector3(1, 1, 1))
        shelfInst.setMatrixAt(s++, m)
      }
    }
  }

  posts.instanceMatrix.needsUpdate = beamsH.instanceMatrix.needsUpdate =
    beamsD.instanceMatrix.needsUpdate = shelfInst.instanceMatrix.needsUpdate = true

  group.add(posts, beamsH, beamsD, shelfInst)

  // simple base frame the racks sit on
  const skid = new THREE.Mesh(new THREE.BoxGeometry(length, 0.06, width + 0.2), mat.paintGrey)
  skid.position.set(length / 2 - (rackWidth + gap) / 2, 0.03, 0)
  skid.receiveShadow = true
  group.add(skid)

  return group
}

// ---- STEAM CHAMBER + CONVEYOR ----
function buildSteamChamber({
  length = 12, width = 2.0, height = 2.6,
  rollerDia = 0.12, rollerGap = 0.45, rollerRows = 2
} = {}) {
  const group = new THREE.Group()

  // outer housing
  const shell = new THREE.Mesh(new THREE.BoxGeometry(length, height, width), mat.steelMid)
  shell.position.set(length / 2, height / 2, 0)
  shell.castShadow = shell.receiveShadow = true
  group.add(shell)

  // side access doors (simple rectangles protruding slightly)
  const doorGeo = new THREE.BoxGeometry(1.2, 1.6, 0.03)
  for (let i = 0; i < 6; i++) {
    const d = new THREE.Mesh(doorGeo, mat.alu)
    d.position.set(1 + i * (length - 2) / 5, 1.0, width / 2 + 0.02)
    group.add(d)
    const d2 = d.clone()
    d2.position.z = -width / 2 - 0.02
    group.add(d2)
  }

  // windows (glass strips on both sides)
  const glass = new THREE.Mesh(new THREE.BoxGeometry(length - 1.2, 0.25, 0.02), mat.glass)
  glass.position.set(length / 2, 1.6, width / 2 + 0.021)
  group.add(glass)
  const glass2 = glass.clone()
  glass2.position.z = -width / 2 - 0.021
  group.add(glass2)

  // conveyor belt (center)
  const belt = new THREE.Mesh(new THREE.BoxGeometry(length - 0.6, 0.02, 1.2), mat.belt)
  belt.position.set(length / 2, 0.6, 0)
  belt.receiveShadow = true
  group.add(belt)

  // rollers (two rows)
  const rollGeo = new THREE.CylinderGeometry(rollerDia / 2, rollerDia / 2, 1.25, 24)
  rollGeo.rotateZ(Math.PI / 2)
  const rollMat = mat.alu
  const count = Math.floor((length - 0.8) / rollerGap)
  const rollers = new THREE.InstancedMesh(rollGeo, rollMat, count * rollerRows)
  const m = new THREE.Matrix4()
  let idx = 0
  for (let r = 0; r < rollerRows; r++) {
    const y = 0.6 + (r === 0 ? 0 : 0.18) // slight vertical stagger
    for (let i = 0; i < count; i++) {
      const x = 0.4 + i * rollerGap
      m.compose(new THREE.Vector3(x, y, 0), new THREE.Quaternion(), new THREE.Vector3(1, 1, 1))
      rollers.setMatrixAt(idx++, m)
    }
  }
  rollers.castShadow = true
  group.add(rollers)

  // top steam pipes + stacks
  const pipe = new THREE.Mesh(new THREE.CylinderGeometry(0.06, 0.06, length, 16), mat.steelDark)
  pipe.rotation.z = Math.PI / 2
  pipe.position.set(length / 2, height + 0.15, -width / 2 - 0.15)
  group.add(pipe)
  const pipe2 = pipe.clone()
  pipe2.position.z = width / 2 + 0.15
  group.add(pipe2)

  const stackGeo = new THREE.CylinderGeometry(0.12, 0.12, 0.9, 20)
  for (let i = 0; i < 4; i++) {
    const s = new THREE.Mesh(stackGeo, mat.paintGrey)
    s.position.set(1 + i * (length - 2) / 3, height + 0.45, 0)
    group.add(s)
  }

  return group
}

// ---- WINDER SECTION ----
function buildWinder({
  length = 4, width = 1.6, height = 2.2,
  heads = 8 // number of winding heads
} = {}) {
  const group = new THREE.Group()

  // base frame
  const base = new THREE.Mesh(new THREE.BoxGeometry(length, 0.12, width), mat.steelDark)
  base.position.set(length / 2, 0.06, 0)
  base.receiveShadow = true
  group.add(base)

  // side posts and top beam
  const postGeo = new THREE.BoxGeometry(0.08, height, 0.08)
  const postL = new THREE.Mesh(postGeo, mat.steelDark)
  postL.position.set(0.15, height / 2, -width / 2 + 0.15)
  const postR = postL.clone(); postR.position.z = width / 2 - 0.15
  const postL2 = postL.clone(); postL2.position.x = length - 0.15
  const postR2 = postR.clone(); postR2.position.x = length - 0.15
  group.add(postL, postR, postL2, postR2)

  const top = new THREE.Mesh(new THREE.BoxGeometry(length - 0.3, 0.1, width - 0.3), mat.steelDark)
  top.position.set(length / 2, height - 0.05, 0)
  group.add(top)

  // winding heads: red cylinders on a back plate
  const backPlate = new THREE.Mesh(new THREE.BoxGeometry(length - 0.4, height - 0.4, 0.06), mat.alu)
  backPlate.position.set(length / 2, (height) / 2, -width / 2 + 0.25)
  group.add(backPlate)

  const headGeo = new THREE.CylinderGeometry(0.12, 0.12, 0.28, 24)
  const headsInst = new THREE.InstancedMesh(headGeo, mat.paintRed, heads)
  const m = new THREE.Matrix4()
  const rows = 2
  const cols = Math.ceil(heads / rows)
  let idx = 0
  for (let r = 0; r < rows; r++) {
    for (let c = 0; c < cols; c++) {
      if (idx >= heads) break
      const x = 0.35 + c * ((length - 0.7) / (cols - 1 || 1))
      const y = 0.6 + r * ((height - 1.2) / (rows - 1 || 1))
      // rotate so cylinder faces forward
      const q = new THREE.Quaternion().setFromEuler(new THREE.Euler(0, 0, Math.PI / 2))
      m.compose(new THREE.Vector3(x, y, -width / 2 + 0.35), q, new THREE.Vector3(1, 1, 1))
      headsInst.setMatrixAt(idx++, m)
    }
  }
  headsInst.castShadow = true
  group.add(headsInst)

  // take-up tray / table
  const tray = new THREE.Mesh(new THREE.BoxGeometry(length - 0.4, 0.06, width - 0.6), mat.paintGrey)
  tray.position.set(length / 2, 1.0, 0.2)
  tray.receiveShadow = true
  group.add(tray)

  return group
}

// ---- BUILD WHOLE LINE ----
function buildSuperbaLine() {
  const root = new THREE.Group()

  // Proportions ~ 6m : 12m : 4m
  const creel = buildCreel({ length: 6, racks: 10 })
  creel.position.set(0, 0, 0)
  root.add(creel)

  const chamber = buildSteamChamber({ length: 12 })
  chamber.position.set(6.2, 0, 0) // small gap after creel
  root.add(chamber)

  const winder = buildWinder({ length: 4, heads: 8 })
  winder.position.set(6.2 + 12.2, 0, 0)
  root.add(winder)

  // helpful origin marker at the start of creel
  const marker = new THREE.AxesHelper(0.6)
  marker.position.set(0, 0.01, 0)
  root.add(marker)

  return root
}

function init() {
  const el = canvasWrap.value
  const { clientWidth: w, clientHeight: h } = el

  // renderer
  renderer = new THREE.WebGLRenderer({ antialias: true })
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  renderer.setSize(w, h)
  renderer.shadowMap.enabled = true
  el.appendChild(renderer.domElement)

  // scene
  scene = new THREE.Scene()
  scene.background = new THREE.Color(0x14171a)

  // camera
  camera = new THREE.PerspectiveCamera(55, w / h, 0.1, 1000)
  camera.position.set(12, 4.5, 10)

  // controls
  controls = new OrbitControls(camera, renderer.domElement)
  controls.target.set(10, 1.2, 0)
  controls.enableDamping = true
  controls.update()

  // lights
  const hemi = new THREE.HemisphereLight(0xffffff, 0x404040, 0.65)
  scene.add(hemi)
  const dir = new THREE.DirectionalLight(0xffffff, 0.9)
  dir.position.set(14, 22, 10)
  dir.castShadow = true
  scene.add(dir)

  // floor only (no back wall)
  const floorGeo = new THREE.PlaneGeometry(80, 30)
  const floor = new THREE.Mesh(floorGeo, mat.floor)
  floor.rotation.x = -Math.PI / 2
  floor.receiveShadow = true
  scene.add(floor)

  const grid = new THREE.GridHelper(80, 160, 0x2a2f33, 0x2a2f33)
  grid.position.y = 0.001
  scene.add(grid)

  // add whole machine
  const line = buildSuperbaLine()
  scene.add(line)

  animate()
}

function animate() {
  frameId = requestAnimationFrame(animate)
  controls?.update()
  renderer.render(scene, camera)
}

function onResize() {
  if (!renderer || !camera) return
  const { clientWidth: w, clientHeight: h } = canvasWrap.value
  renderer.setSize(w, h)
  camera.aspect = w / h
  camera.updateProjectionMatrix()
}

function resetView() {
  camera.position.set(12, 4.5, 10)
  controls.target.set(10, 1.2, 0)
  controls.update()
}

onMounted(() => {
  init()
  window.addEventListener('resize', onResize)
})
onBeforeUnmount(() => {
  cancelAnimationFrame(frameId)
  window.removeEventListener('resize', onResize)
  controls?.dispose()
  renderer?.dispose()
})
</script>

<style scoped>
.page {
  height: 100%;
  display: flex;
  flex-direction: column;
}

.toolbar {
  position: relative;
  z-index: 2;
  background: rgba(0, 0, 0, .35);
  backdrop-filter: blur(6px);
  border-bottom: 1px solid rgba(255, 255, 255, .06);
}

.canvas-wrap {
  flex: 1;
  width: 100%;
  height: calc(100% - 44px);
  position: relative;
}

.bg-dark {
  background: #101214;
}
</style>
