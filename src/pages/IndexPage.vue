<template>
  <q-page class="page">
    <div class="toolbar row items-center justify-between q-pa-sm">
      <div class="text-subtitle1">Superba Lines ×12 + Side L Conveyor</div>
      <div class="row items-center q-gutter-sm">
        <q-btn dense flat icon="info" label="Auto tips ON" @click="() => {
          for (let i = 0; i < 4; i++) {
            setSectionTooltip(i, 'trash', { text: `Line ${i + 1} • Trash bin`, auto: true })
          }
        }" />
        <q-btn dense flat icon="tag" label="Set metrics" @click="() => {
          setSectionMetric(0, 'trash', { text: '82%' })
          setSectionMetric(0, 'winder', { text: '1.2 t/h' })
          setSectionMetric(1, 'chamber', { text: '95°C' })
        }" />

        <q-btn dense flat icon="delete" label="Winder #1: 30% waste" @click="() => setWinderWaste(0, 0.3)" />
        <q-btn dense flat icon="delete_forever" label="Winder #3: 85% waste" @click="() => setWinderWaste(2, 0.85)" />

        <q-btn dense flat icon="flash_on" label="Blink 3rd Winder"
          @click="() => startBlink(2, 'winder', { color: '#ff0000', intensity: 1.5, freq: 3, duration: 4 })" />
        <q-btn dense flat icon="palette" label="Conveyor #1 Blue"
          @click="() => setSectionColor(0, 'conveyor', { color: '#1e90ff', emissive: 0.2 })" />
        <q-btn dense flat icon="stop" label="Stop All Blinks" @click="stopAllBlinks" />
        <q-btn dense flat icon="refresh" label="Reset view" @click="resetView" />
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

// ---------- Materials (light palette for white scene) ----------
const baseMat = {
  floor: new THREE.MeshStandardMaterial({ color: 0xffffff, metalness: 0.0, roughness: 0.95 }),
  steelDark: new THREE.MeshStandardMaterial({ color: 0x4a4f55, metalness: 0.6, roughness: 0.35 }),
  steelMid: new THREE.MeshStandardMaterial({ color: 0xbec6cc, metalness: 0.6, roughness: 0.35 }),
  alu: new THREE.MeshStandardMaterial({ color: 0xd7dde2, metalness: 0.8, roughness: 0.25 }),
  paintRed: new THREE.MeshStandardMaterial({ color: 0xc0392b, metalness: 0.4, roughness: 0.45 }),
  paintGrey: new THREE.MeshStandardMaterial({ color: 0xaab2b9, metalness: 0.2, roughness: 0.7 }),
  belt: new THREE.MeshStandardMaterial({ color: 0x2f3133, metalness: 0.1, roughness: 0.9 }),
  glass: new THREE.MeshPhysicalMaterial({ color: 0x9fc6e3, transmission: 0.55, roughness: 0.05, transparent: true })
}

// ---------- Helpers ----------
function ensureEmissive(mat) {
  if (!('emissive' in mat)) return
  if (mat.emissiveIntensity == null) mat.emissiveIntensity = 1
}
function setMatColor(mat, color, emissive) {
  if (color) mat.color?.set(color)
  if (emissive != null && 'emissive' in mat) {
    ensureEmissive(mat)
    mat.emissive.set(color || 0x000000)
    mat.emissiveIntensity = emissive
  }
}

// ---------- Creel / Stands ----------
function buildCreel({
  length = 6, depth = 0.55, height = 2.1,
  racks = 10, shelves = 4, post = 0.05, beam = 0.04, gap = 0.06
} = {}) {
  const group = new THREE.Group()
  const rackWidth = length / racks - gap

  // use dedicated materials so this creel can be tinted/blinked independently
  const mSteel = baseMat.steelDark.clone()
  const mShelf = baseMat.alu.clone()

  const postGeo = new THREE.BoxGeometry(post, height, post)
  const beamHGeo = new THREE.BoxGeometry(rackWidth - post * 2, beam, post)
  const beamDGeo = new THREE.BoxGeometry(post, beam, depth - post * 2)
  const shelfGeo = new THREE.BoxGeometry(rackWidth - post * 2, beam * 1.2, depth - post * 2)

  const posts = new THREE.InstancedMesh(postGeo, mSteel, racks * 4)
  const beamsH = new THREE.InstancedMesh(beamHGeo, mSteel, racks * (shelves + 1) * 2)
  const beamsD = new THREE.InstancedMesh(beamDGeo, mSteel, racks * (shelves + 1) * 2)
  const shelvesInst = new THREE.InstancedMesh(shelfGeo, mShelf, racks * shelves)
  posts.castShadow = beamsH.castShadow = beamsD.castShadow = shelvesInst.castShadow = true

  let p = 0, bh = 0, bd = 0, s = 0
  const y0 = height / 2
  const m = new THREE.Matrix4()
  let xCursor = 0

  for (let i = 0; i < racks; i++) {
    const xBase = xCursor; xCursor += rackWidth + gap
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
        shelvesInst.setMatrixAt(s++, m)
      }
    }
  }

  posts.instanceMatrix.needsUpdate = beamsH.instanceMatrix.needsUpdate =
    beamsD.instanceMatrix.needsUpdate = shelvesInst.instanceMatrix.needsUpdate = true

  group.add(posts, beamsH, beamsD, shelvesInst)

  // expose materials for section control
  const materials = [mSteel, mShelf]
  return { group, materials }
}

// ---------- Main conveyor for a machine ----------
function buildConveyor({ length, beltWidth = 1.2, beltY = 0.40, rollerDia = 0.12, rollerGap = 0.45 }) {
  const group = new THREE.Group()
  // unique materials per machine
  const mBelt = baseMat.belt.clone()
  const mRail = baseMat.steelDark.clone()
  const mRoll = baseMat.alu.clone()

  const belt = new THREE.Mesh(new THREE.BoxGeometry(length, 0.02, beltWidth), mBelt)
  belt.position.set(length / 2, beltY, 0)
  belt.name = 'conveyor.belt'
  belt.userData.partId = 'conveyor.belt'
  belt.receiveShadow = true
  group.add(belt)

  const railGeo = new THREE.BoxGeometry(length, 0.05, 0.03)
  const railL = new THREE.Mesh(railGeo, mRail); railL.position.set(length / 2, beltY + 0.1, -beltWidth / 2 - 0.015)
  const railR = railL.clone(); railR.position.z = beltWidth / 2 + 0.015
  group.add(railL, railR)

  const rollGeo = new THREE.CylinderGeometry(rollerDia / 2, rollerDia / 2, beltWidth + 0.05, 24)
  rollGeo.rotateZ(Math.PI / 2)
  const count = Math.floor(length / rollerGap)
  const rollers = new THREE.InstancedMesh(rollGeo, mRoll, count)
  const m = new THREE.Matrix4()
  for (let i = 0; i < count; i++) {
    const x = (i + 0.5) * rollerGap
    m.compose(new THREE.Vector3(x, beltY - 0.07, 0), new THREE.Quaternion(), new THREE.Vector3(1, 1, 1))
    rollers.setMatrixAt(i, m)
  }
  rollers.castShadow = true
  group.add(rollers)

  return { group, materials: [mBelt, mRail, mRoll] }
}

// ---------- Small steam housing over conveyor ----------
function buildSteamHousingOverConveyor({ length = 7, width = 1.6, height = 1.8, startX = 0, beltY = 0.40 } = {}) {
  const group = new THREE.Group()
  // unique material so this housing can be tinted/blinked
  const mShell = baseMat.steelMid.clone()

  const shell = new THREE.Mesh(new THREE.BoxGeometry(length, height, width), mShell)
  shell.name = 'chamber.shell'; shell.userData.partId = 'chamber.shell'
  shell.position.set(startX + length / 2, beltY + height / 2 - 0.05, 0)
  shell.castShadow = shell.receiveShadow = true
  group.add(shell)

  // windows – leave neutral (optional)
  const glass = new THREE.Mesh(new THREE.BoxGeometry(length - 1.0, 0.18, 0.02), baseMat.glass.clone())
  glass.position.set(startX + length / 2, beltY + 1.1, width / 2 + 0.021)
  const glass2 = glass.clone(); glass2.position.z = -width / 2 - 0.021
  group.add(glass, glass2)

  return { group, materials: [mShell] }
}

// ---------- Winder (7 sections × 3 rows) ----------
function buildWinder({ sectionWidth = 0.5, sections = 7, width = 1.6, height = 2.2, rowCount = 3 } = {}) {
  const length = sectionWidth * sections
  const group = new THREE.Group()

  const mBase = baseMat.steelDark.clone()
  const mBack = baseMat.alu.clone()
  const mBob = baseMat.paintRed.clone()
  const mTable = baseMat.paintGrey.clone()

  const base = new THREE.Mesh(new THREE.BoxGeometry(length, 0.12, width), mBase)
  base.name = 'winder.base'; base.userData.partId = 'winder.base'
  base.position.set(length / 2, 0.06, 0)
  base.receiveShadow = true
  group.add(base)

  const backPlate = new THREE.Mesh(new THREE.BoxGeometry(length - 0.2, height - 0.4, 0.06), mBack)
  backPlate.position.set(length / 2, height / 2, -width / 2 + 0.25)
  backPlate.name = 'winder.backplate'; backPlate.userData.partId = 'winder.backplate'
  group.add(backPlate)

  const bobbinGeo = new THREE.CylinderGeometry(0.10, 0.10, 0.26, 24)
  bobbinGeo.rotateZ(Math.PI / 2)
  const total = sections * rowCount
  const bobbins = new THREE.InstancedMesh(bobbinGeo, mBob, total)
  const mat = new THREE.Matrix4()
  let idx = 0
  for (let c = 0; c < sections; c++) {
    const x = 0.25 + c * 0.5
    for (let r = 0; r < rowCount; r++) {
      const y = 0.6 + r * 0.5
      mat.compose(new THREE.Vector3(x, y, -width / 2 + 0.35), new THREE.Quaternion(), new THREE.Vector3(1, 1, 1))
      bobbins.setMatrixAt(idx++, mat)
    }
  }
  bobbins.castShadow = true
  bobbins.name = 'winder.bobbin'; bobbins.userData.partId = 'winder.bobbin' // InstancedMesh
  group.add(bobbins)

  const table = new THREE.Mesh(new THREE.BoxGeometry(length - 0.3, 0.06, width - 0.7), mTable)
  table.position.set(length / 2, 1.0, 0.15)
  table.receiveShadow = true
  group.add(table)

  return { group, materials: [mBase, mBack, mBob, mTable] }
}

// ---------- Build ONE machine and gather section materials ----------
function buildSingleMachine() {
  const root = new THREE.Group()

  // X lengths (m)
  const creelLen = 6
  const chamberLen = 7
  const winderLen = 0.5 * 7
  const gapX = 0.2

  // Z layout
  const zConveyor = 0
  const zWinder = -2.1
  const zStands = -1.9

  const fullLength = creelLen + gapX + chamberLen + gapX + winderLen
  const beltY = 0.40

  const conveyor = buildConveyor({ length: fullLength, beltY })
  root.add(conveyor.group)

  const housingStartX = creelLen + gapX
  const chamber = buildSteamHousingOverConveyor({ length: chamberLen, startX: housingStartX, beltY })
  root.add(chamber.group)

  const winder = buildWinder()
  winder.group.position.set(creelLen + gapX + chamberLen + gapX, 0, zWinder)
  root.add(winder.group)

  const creel = buildCreel({ length: creelLen })
  creel.group.position.set(0, 0, zStands)
  root.add(creel.group)

  // Trashcan at the winder's end (slightly beyond the winder, same Z)
  const winderStartX = creelLen + gapX + chamberLen + gapX
  const trash = buildTrashCan({ radius: 0.18, height: 0.65 })

  // place it near the winder’s right edge (X) and front (Z) so it's visible
  trash.group.position.set(winderStartX + winderLen + 0.35, 0, zWinder + 0.35)
  root.add(trash.group)


  // map of section => array of materials for control
  const sectionMaterials = {
    stands: creel.materials,
    conveyor: conveyor.materials,
    chamber: chamber.materials,
    winder: winder.materials,
    trash: trash.materials
  }

  // anchors used for tooltips/badges
  // (tune offsets if you like)
  const anchors = {
    conveyor: new THREE.Vector3(fullLength * 0.5, beltY + 0.25, zConveyor),
    chamber: new THREE.Vector3(housingStartX + chamberLen * 0.5, beltY + 1.3, 0.8),
    winder: new THREE.Vector3(winderStartX + winderLen * 0.5, 1.35, zWinder + 0.7),
    stands: new THREE.Vector3(creelLen * 0.5, 1.5, zStands - 0.4),
    trash: new THREE.Vector3(trash.group.position.x, 0.75, trash.group.position.z),
  }

  conveyor.group.userData.section = 'conveyor'
  chamber.group.userData.section = 'chamber'
  winder.group.userData.section = 'winder'
  creel.group.userData.section = 'stands'
  trash.group.userData.section = 'trash'

  // store anchors on the section groups as well (handy for click lookup)
  conveyor.group.userData.anchor = anchors.conveyor
  chamber.group.userData.anchor = anchors.chamber
  winder.group.userData.anchor = anchors.winder
  creel.group.userData.anchor = anchors.stands
  trash.group.userData.anchor = anchors.trash


  return { root, sectionMaterials, fullLength, setTrashFill: trash.setFillRatio, anchors }
}

// ---------- Build N machines in parallel ----------
const machines = []   // { root, sectionMaterials, blink?: { [section]: BlinkState } }
const MACHINE_COUNT = 12
const Z_SPACING = 4.3

// ---------- Blue L-shaped conveyor outline (scene-level) ----------
function buildConveyorOutlineL({ points, radius = 0.06, color = 0x09b2d1 } = {}) {
  const curve = new THREE.CatmullRomCurve3(points, false, 'catmullrom', 0.0)
  const tube = new THREE.TubeGeometry(curve, 200, radius, 16, false)
  const mat = new THREE.MeshStandardMaterial({
    color, metalness: 0.2, roughness: 0.35,
    emissive: new THREE.Color(color), emissiveIntensity: 0.25
  })
  const mesh = new THREE.Mesh(tube, mat)
  const group = new THREE.Group(); group.add(mesh)
  return { group, curve, length: curve.getLength() }   // <-- expose curve & length
}

function buildCrate({ x = 1.0, y = 0.6, z = 0.8 } = {}) {
  const g = new THREE.Group()
  const body = new THREE.Mesh(new THREE.BoxGeometry(x, y, z),
    new THREE.MeshStandardMaterial({ color: 0x8b5a2b, roughness: 0.8, metalness: 0.1 }))
  body.castShadow = body.receiveShadow = true
  body.name = 'crate'
  g.add(body)
  return { group: g }
}

// ---------- Orange UV inspection station (scene-level) ----------
function buildUVStation({ x = 2.0, y = 0.35, z = 1.2, color = 0xff6a00 } = {}) {
  const group = new THREE.Group()
  const mat = new THREE.MeshStandardMaterial({
    color,
    metalness: 0.2,
    roughness: 0.5,
    emissive: new THREE.Color(color),
    emissiveIntensity: 0.35
  })
  const box = new THREE.Mesh(new THREE.BoxGeometry(x, y, z), mat)
  box.castShadow = true
  box.receiveShadow = true
  box.name = 'uv.station'
  group.add(box)
  return { group }
}



function buildFactory() {
  const factory = new THREE.Group()
  for (let i = 0; i < MACHINE_COUNT; i++) {
    const m = buildSingleMachine()
    m.root.position.z = i * Z_SPACING
    // tag each section root with machineIndex for hit-testing
    m.root.traverse(obj => {
      if (obj.userData?.section) obj.userData.machineIndex = i
    })
    factory.add(m.root)
    machines.push(m)
  }
  return factory
}

function buildTrashCan({ radius = 0.18, height = 0.65 } = {}) {
  const group = new THREE.Group()

  // materials unique per can so we can tint/blink independently
  const mShell = baseMat.steelDark.clone()
  const mRim = baseMat.steelMid.clone()
  const mFill = new THREE.MeshStandardMaterial({ color: 0x3cb371, metalness: 0.1, roughness: 0.8 }) // green -> will interpolate

  // can shell
  const shellGeo = new THREE.CylinderGeometry(radius, radius, height, 36, 1, true)
  const shell = new THREE.Mesh(shellGeo, mShell)
  shell.position.y = height / 2
  shell.name = 'trash.shell'; shell.userData.partId = 'trash.shell'
  shell.castShadow = shell.receiveShadow = true
  group.add(shell)

  // rim on top
  const rimGeo = new THREE.TorusGeometry(radius, 0.02, 16, 48)
  rimGeo.rotateX(Math.PI / 2)
  const rim = new THREE.Mesh(rimGeo, mRim)
  rim.position.y = height
  rim.name = 'trash.rim'; rim.userData.partId = 'trash.rim'
  group.add(rim)

  // base (disc)
  const baseGeo = new THREE.CircleGeometry(radius * 0.98, 36)
  baseGeo.rotateX(-Math.PI / 2)
  const base = new THREE.Mesh(baseGeo, mShell)
  base.receiveShadow = true
  base.name = 'trash.base'; base.userData.partId = 'trash.base'
  group.add(base)

  // inner “fill” (slightly smaller for clearance)
  const fillGeo = new THREE.CylinderGeometry(radius * 0.92, radius * 0.92, height * 0.001, 24) // start almost empty
  const fill = new THREE.Mesh(fillGeo, mFill)
  fill.position.y = 0 // we’ll scale from the bottom
  fill.castShadow = true
  fill.name = 'trash.fill'; fill.userData.partId = 'trash.fill'
  group.add(fill)

  // keep a neat pivot so scaling works bottom-up:
  const fillPivot = new THREE.Group()
  fillPivot.position.y = 0
  fillPivot.add(fill)
  group.add(fillPivot)

  // helper to set 0..1 fill and color gradient (green -> yellow -> red)
  function setFillRatio(r) {
    const ratio = THREE.MathUtils.clamp(r, 0, 1)
    const minH = 0.33, midH = 0.16, maxH = 0.0 // HSV-ish hues for green/yellow/red
    const hue = ratio < 0.5
      ? THREE.MathUtils.lerp(minH, midH, ratio / 0.5)
      : THREE.MathUtils.lerp(midH, maxH, (ratio - 0.5) / 0.5)
    // quick HSV->RGB via three's Color.setHSL (close enough for our purpose)
    const c = new THREE.Color().setHSL(hue, 0.75, 0.45)
    mFill.color.copy(c)

    const h = height * (ratio * 0.98) // keep a lil headroom
    fill.scale.set(1, Math.max(h / (height * 0.001), 0.001), 1) // scale Y
    fill.position.y = h / 2 // keep bottom at y=0
  }

  const materials = [mShell, mRim, mFill]
  setFillRatio(0)

  return { group, materials, setFillRatio }
}


// metrics: update waste badge as % alongside your trash fill
function setWinderWaste(index, ratio) {
  const m = machines[index]
  if (!m || typeof m.setTrashFill !== 'function') return
  m.setTrashFill(ratio)
  const pct = Math.round(100 * THREE.MathUtils.clamp(ratio, 0, 1))
  setSectionMetric(index, 'trash', { text: `${pct}%` })
  if (ratio >= 0.8) {
    startBlink(index, 'trash', { color: '#ff0000', intensity: 1.2, freq: 3, duration: 2.5 })
    setSectionTooltip(index, 'trash', { text: `Trash ${pct}% – near full`, show: true })
  }
}

// expose globally
window.setWinderWaste = setWinderWaste



// ---------- Blinking & color API ----------
/*
  setSectionColor(index, section, { color?: string|number, emissive?: number })
  startBlink(index, section, { color='#ff0000', intensity=1.0, freq=2, duration=3 })
  stopBlink(index, section)
  stopAllBlinks()
*/
function setSectionColor(index, section, { color, emissive } = {}) {
  const m = machines[index]
  if (!m || !m.sectionMaterials[section]) return
  m.sectionMaterials[section].forEach(mat => setMatColor(mat, color, emissive))
}
function startBlink(index, section, { color = '#ff0000', intensity = 1.0, freq = 2, duration = 3 } = {}) {
  const m = machines[index]
  if (!m || !m.sectionMaterials[section]) return
  const now = performance.now() / 1000
  if (!m.blink) m.blink = {}
  m.blink[section] = { start: now, duration, freq, color, intensity, active: true }
}
function stopBlink(index, section) {
  const m = machines[index]
  if (!m || !m.blink?.[section]) return
  m.blink[section].active = false
  // clear emissive
  m.sectionMaterials[section].forEach(mat => { if ('emissive' in mat) mat.emissive.setRGB(0, 0, 0) })
}
function stopAllBlinks() {
  machines.forEach((m, idx) => {
    if (!m.blink) return
    Object.keys(m.blink).forEach(sec => stopBlink(idx, sec))
  })
}

// expose globally (so you can call from anywhere)
window.setSectionColor = setSectionColor
window.startBlink = startBlink
window.stopBlink = stopBlink
window.stopAllBlinks = stopAllBlinks


// ---------- Tooltip & Metric Badges ----------
const raycaster = new THREE.Raycaster()
const mouse = new THREE.Vector2()

// maps "i:section" -> { text, auto, shown, el, anchorOverride? }
const tooltipState = new Map()
// maps "i:section" -> { text, el }
const badgeState = new Map()

function keyFor(i, section) { return `${i}:${section}` }

function getSectionRootFromIntersect(obj) {
  let cur = obj
  while (cur && cur !== scene) {
    if (cur.userData?.section) return cur
    cur = cur.parent
  }
  return null
}

function worldToScreen(v3) {
  const { clientWidth: w, clientHeight: h } = canvasWrap.value
  const p = v3.clone().project(camera)
  return {
    x: (p.x * 0.5 + 0.5) * w,
    y: (-p.y * 0.5 + 0.5) * h,
    behind: p.z > 1 || p.z < -1
  }
}

function ensureTooltipEl(k) {
  let st = tooltipState.get(k)
  if (!st) return null
  if (!st.el) {
    st.el = document.createElement('div')
    st.el.className = 'tooltip'
    st.el.style.display = 'none'
    st.el.textContent = st.text || ''
    overlayEl.appendChild(st.el)
  }
  return st.el
}

function ensureBadgeEl(k) {
  let st = badgeState.get(k)
  if (!st) return null
  if (!st.el) {
    st.el = document.createElement('div')
    st.el.className = 'badge'
    st.el.style.display = 'none'
    st.el.textContent = st.text || ''
    overlayEl.appendChild(st.el)
  }
  return st.el
}

function updateOverlayPositions() {
  // tooltips
  tooltipState.forEach((st, k) => {
    const [iStr, section] = k.split(':'); const i = +iStr
    if (!st.shown) { if (st.el) st.el.style.display = 'none'; return }
    const m = machines[i]; if (!m) return
    const anchor = st.anchorOverride || m.anchors?.[section]
    if (!anchor) return
    const world = anchor.clone().add(m.root.position)
    const s = worldToScreen(world)
    if (!st.el) ensureTooltipEl(k)
    if (!st.el) return
    if (s.behind) { st.el.style.display = 'none'; return }
    st.el.style.display = 'block'
    st.el.style.left = `${s.x}px`
    st.el.style.top = `${s.y}px`
  })
  // badges
  badgeState.forEach((st, k) => {
    const [iStr, section] = k.split(':'); const i = +iStr
    const m = machines[i]; if (!m) return
    const anchor = m.anchors?.[section]
    if (!anchor) return
    const world = anchor.clone().add(m.root.position)
    const s = worldToScreen(world)
    if (!st.el) ensureBadgeEl(k)
    if (!st.el) return
    if (s.behind) { st.el.style.display = 'none'; return }
    st.el.style.display = 'block'
    st.el.style.left = `${s.x}px`
    st.el.style.top = `${s.y}px`
  })
}

function onPointerMove(e) {
  const rect = renderer.domElement.getBoundingClientRect()
  mouse.x = ((e.clientX - rect.left) / rect.width) * 2 - 1
  mouse.y = -((e.clientY - rect.top) / rect.height) * 2 + 1

  raycaster.setFromCamera(mouse, camera)
  const intersects = raycaster.intersectObjects(scene.children, true)
  const hit = intersects.find(i => getSectionRootFromIntersect(i.object))
  const secRoot = hit ? getSectionRootFromIntersect(hit.object) : null
  const newKey = secRoot ? keyFor(secRoot.userData.machineIndex, secRoot.userData.section) : null

  if (hoveredKey !== newKey) {
    hoveredKey = newKey
    // show/hide auto tooltips
    tooltipState.forEach((st, k) => {
      if (st.auto) st.shown = (k === hoveredKey)
    })
  }
}


// ---------- Picking API (DB-friendly payload) ----------
let pickHandler = null
function setPickHandler(fn) { pickHandler = fn }
window.setPickHandler = setPickHandler

function objectPath(obj) {
  const names = []
  let cur = obj
  while (cur && cur !== scene) { names.push(cur.name || cur.type); cur = cur.parent }
  return names.reverse()
}

function toPlainVec3(v) { return { x: v.x, y: v.y, z: v.z } }

function buildPickPayload(hit) {
  const secRoot = getSectionRootFromIntersect(hit.object)
  const section = secRoot?.userData?.section ?? null
  const machineIndex = secRoot?.userData?.machineIndex ?? null

  // local coords relative to the section root (useful for DB keys / CAD refs)
  const local = secRoot ? secRoot.worldToLocal(hit.point.clone()) : null

  const payload = {
    machineIndex,                           // 0..MACHINE_COUNT-1
    machineId: machineIndex != null ? `M${machineIndex + 1}` : null, // human label
    section,                                // 'conveyor' | 'winder' | 'chamber' | ...
    partId: hit.object.userData?.partId || null, // our stable ID strings above
    partName: hit.object.name || hit.object.type,
    objectType: hit.object.type,            // 'Mesh' | 'InstancedMesh' | ...
    instanceId: hit.instanceId ?? null,     // only for InstancedMesh
    world: toPlainVec3(hit.point),
    local: local ? toPlainVec3(local) : null,
    normalWorld: toPlainVec3(hit.face?.normal.clone().applyMatrix3(new THREE.Matrix3().getNormalMatrix(hit.object.matrixWorld)) || new THREE.Vector3()),
    uv: hit.uv ? { x: hit.uv.x, y: hit.uv.y } : null,
    path: objectPath(hit.object),           // scene graph path (readable breadcrumb)
    timestamp: Date.now()
  }
  return payload
}

// ===== Click popups (place near your tooltip code, top-level) =====
let overlayUIEl        // created in initThree()
const popups = []      // [{ el, world:THREE.Vector3, machineIndex, section }]

function updatePopupPositions() {
  popups.forEach(p => {
    const s = worldToScreen(p.world)
    if (!p.el) return
    if (s.behind) { p.el.style.display = 'none'; return }
    p.el.style.display = 'block'
    p.el.style.left = `${s.x}px`
    p.el.style.top = `${s.y}px`
  })
}
function closePopup(p) {
  p.el?.remove()
  const i = popups.indexOf(p)
  if (i >= 0) popups.splice(i, 1)
}

// default formatter (you can override with setClickPopupFormatter)
let clickPopupFormatter = ({ object, section, machineIndex, point }) => {
  const mid = (machineIndex ?? -1) + 1
  const pos = point ? `x:${point.x.toFixed(2)} y:${point.y.toFixed(2)} z:${point.z.toFixed(2)}` : ''
  return `
    <div class="title">${section || 'part'} • M${mid}</div>
    <div>${object.name || object.type}</div>
    <div style="opacity:.7">${pos}</div>
  `
}
function setClickPopupFormatter(fn) { clickPopupFormatter = fn }
window.setClickPopupFormatter = setClickPopupFormatter

function showPopupAt({ world, html, machineIndex = null, section = null }) {
  if (!overlayUIEl) return null
  const el = document.createElement('div')
  el.className = 'popup'
  el.innerHTML = `${html}<button class="close" title="Close">✕</button>`
  overlayUIEl.appendChild(el)
  const p = { el, world: world.clone(), machineIndex, section }
  popups.push(p)
  el.querySelector('.close')?.addEventListener('click', () => closePopup(p))
  return p
}
window.showPopupAt = showPopupAt   // optional: expose for debugging



function onClick(e) {
  const rect = renderer.domElement.getBoundingClientRect()
  mouse.x = ((e.clientX - rect.left) / rect.width) * 2 - 1
  mouse.y = -((e.clientY - rect.top) / rect.height) * 2 + 1

  raycaster.setFromCamera(mouse, camera)
  const intersects = raycaster.intersectObjects(scene.children, true)
  const hit = intersects.find(i => getSectionRootFromIntersect(i.object))

  // Clicked blank space: close popups and bail
  if (!hit) { while (popups.length) closePopup(popups[0]); return }

  const secRoot = getSectionRootFromIntersect(hit.object)
  const k = keyFor(secRoot.userData.machineIndex, secRoot.userData.section)
  const st = tooltipState.get(k)
  if (st) st.shown = !st.shown

  const pick = buildPickPayload(hit)

  let handled = false
  if (typeof pickHandler === 'function') {
    try { handled = !!pickHandler(pick) } catch (err) { console.error(err) }
  }
  if (!handled) {
    const html = clickPopupFormatter({
      object: hit.object,
      section: pick.section,
      machineIndex: pick.machineIndex,
      point: hit.point,
    })
    showPopupAt({ world: hit.point, html, machineIndex: pick.machineIndex, section: pick.section })
  }
}


// Public API
function setSectionTooltip(machineIndex, section, { text, auto = false, show = false, anchor /* THREE.Vector3 or {x,y,z} */ } = {}) {
  const k = keyFor(machineIndex, section)
  const prev = tooltipState.get(k) || {}
  const next = { ...prev, text, auto, shown: show || prev.shown }
  if (anchor) next.anchorOverride = new THREE.Vector3(anchor.x, anchor.y, anchor.z)
  tooltipState.set(k, next)
  const el = ensureTooltipEl(k)
  if (el && text != null) el.textContent = text
}
function showSectionTooltip(machineIndex, section) {
  const k = keyFor(machineIndex, section)
  const st = tooltipState.get(k); if (!st) return
  st.shown = true
}
function hideSectionTooltip(machineIndex, section) {
  const k = keyFor(machineIndex, section)
  const st = tooltipState.get(k); if (!st) return
  st.shown = false
}

function setSectionMetric(machineIndex, section, { text }) {
  const k = keyFor(machineIndex, section)
  const prev = badgeState.get(k) || {}
  const next = { ...prev, text: String(text ?? '') }
  badgeState.set(k, next)
  const el = ensureBadgeEl(k)
  if (el) el.textContent = next.text
}
function clearSectionMetric(machineIndex, section) {
  const k = keyFor(machineIndex, section)
  const st = badgeState.get(k)
  if (st?.el) st.el.remove()
  badgeState.delete(k)
}

// expose globally
window.setSectionTooltip = setSectionTooltip
window.showSectionTooltip = showSectionTooltip
window.hideSectionTooltip = hideSectionTooltip
window.setSectionMetric = setSectionMetric
window.clearSectionMetric = clearSectionMetric

let overlayEl   // absolute div over the canvas
let hoveredKey = null

// ---------- Three.js bootstrap ----------
function initThree() {
  const el = canvasWrap.value
  const { clientWidth: w, clientHeight: h } = el

  renderer = new THREE.WebGLRenderer({ antialias: true, alpha: false })
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  renderer.setSize(w, h)
  renderer.shadowMap.enabled = true
  renderer.toneMapping = THREE.ACESFilmicToneMapping
  renderer.toneMappingExposure = 1.35
  el.appendChild(renderer.domElement)

  // overlay (for HTML tooltips)
  overlayEl = document.createElement('div')
  overlayEl.className = 'overlay-layer'
  el.appendChild(overlayEl)

  // NEW: interactive overlay for popups (receives clicks)
  overlayUIEl = document.createElement('div')
  overlayUIEl.className = 'overlay-ui-layer'
  overlayUIEl.style.pointerEvents = 'none' // parent transparent
  el.appendChild(overlayUIEl)


  scene = new THREE.Scene()
  scene.background = new THREE.Color(0xffffff)

  camera = new THREE.PerspectiveCamera(55, w / h, 0.1, 5000)
  camera.position.set(18, 8, 20)

  controls = new OrbitControls(camera, renderer.domElement)
  controls.target.set(10, 1.1, (MACHINE_COUNT - 1) * Z_SPACING * 0.5)
  controls.enableDamping = true
  controls.update()

  // bright lights
  const amb = new THREE.AmbientLight(0xffffff, 0.7)
  scene.add(amb)
  const hemi = new THREE.HemisphereLight(0xffffff, 0xf5f5f5, 0.7)
  scene.add(hemi)
  const dir = new THREE.DirectionalLight(0xffffff, 1.0)
  dir.position.set(20, 30, 20)
  dir.castShadow = true
  dir.shadow.mapSize.set(2048, 2048)
  scene.add(dir)

  // white floor
  const floor = new THREE.Mesh(new THREE.PlaneGeometry(300, 300), baseMat.floor)
  floor.rotation.x = -Math.PI / 2
  floor.receiveShadow = true
  scene.add(floor)

  // 12 parallel machines
  // 12 parallel machines
  const factory = buildFactory()
  scene.add(factory)

  // --- L-outline (belt) + UV station, aligned to actual factory extents ---
  {
    // 2) Compute limits from your layout
    const fullLen = machines[0]?.fullLength ?? 20
    const zMinSection = -2.1                       // winder row (front-most)
    const zMax = (MACHINE_COUNT - 1) * Z_SPACING   // back-most

    // margins (name by axis to avoid confusion)
    const marginXRight = 1.6;   // extra space to the RIGHT ( +X )
    const marginXLeft = 0.8;   // extra space to the LEFT  ( -X )
    const marginZFront = 0.9;   // extra space to the FRONT ( -Z, toward viewer )
    const marginZBack = 0.8;   // extra space to the BACK  ( +Z )

    const minX = -marginXLeft;
    const maxX = fullLen + 0.5;
    const minZ = zMinSection - marginZFront;       // bottom (front) run Z
    const maxZ = zMax + marginZBack;               // top (back) end Z
    const rightX = maxX + marginXRight;            // right leg X
    const yLift = 0.03;

    // --- L-outline (belt) + UV station ---
    const L = buildConveyorOutlineL({
      points: [
        new THREE.Vector3(minX, yLift, minZ),
        new THREE.Vector3(rightX, yLift, minZ),
        new THREE.Vector3(rightX, yLift, maxZ)
      ],
      radius: 0.12, color: 0x11b9e4
    })
    L.group.name = 'CONVEYOR_OUTLINE_L'
    scene.add(L.group)

    // Keep references for animation
    let conveyorPath = L.curve
    let conveyorPathLen = L.length

    // Crate that rides the path
    const crateObj = buildCrate()
    const crate = crateObj.group
    scene.add(crate)

    // 4) UV station ALONG THE BOTTOM RUN (not the right leg)
    const uv = buildUVStation({ x: 2.2, y: 0.38, z: 1.0, color: 0xff6a00 })
    uv.group.name = 'UV_STATION'

    // distance in from the blue tube so it doesn't intersect
    const uvInset = 0.55

    // fixed near the bottom conveyor line
    const uvZ = minZ + uvInset

    // slide along the bottom from left→right (0..1)
    const tAlong = 0.55
    const uvX = THREE.MathUtils.lerp(minX, maxX, tAlong)
    console.log(uvX)


    // sit on the floor with correct height
    const uvY = uv.group.children[0].geometry.parameters.height / 2

    uv.group.position.set(uvX, uvY, uvZ)
    scene.add(uv.group)

  }


  animate()
}

// --- crate + path animation state (module scope) ---
let conveyorPath = null
let conveyorPathLen = 0
let crate = null
let crateT = 0            // 0..1 along path
let crateSpeed = 2.0      // m/s along the curve
let lastCrateTime = null

function animate() {
  frameId = requestAnimationFrame(animate)
  const t = performance.now() / 1000

  // per-section blink animation
  for (const m of machines) {
    if (!m.blink) continue
    for (const [section, st] of Object.entries(m.blink)) {
      if (!st?.active) continue
      const elapsed = t - st.start
      const within = st.duration == null || elapsed < st.duration
      if (!within) {
        st.active = false
        m.sectionMaterials[section].forEach(mat => { if ('emissive' in mat) mat.emissive.setRGB(0, 0, 0) })
      } else {
        const pulse = 0.5 + 0.5 * Math.sin(2 * Math.PI * st.freq * elapsed)
        m.sectionMaterials[section].forEach(mat => {
          if (!('emissive' in mat)) return
          ensureEmissive(mat)
          mat.emissive.set(st.color)
          mat.emissiveIntensity = pulse * st.intensity
        })
      }
    }
  }


  const now = performance.now() / 1000
  if (lastCrateTime == null) lastCrateTime = now
  const dt = now - lastCrateTime
  lastCrateTime = now

  if (conveyorPath && conveyorPathLen > 0) {
    // convert linear speed to param speed
    crateT = (crateT + (crateSpeed * dt) / conveyorPathLen) % 1

    // position a bit above the blue line
    const p = conveyorPath.getPointAt(crateT)
    p.y += 0.25               // lift onto the conveyor

    // face the direction of travel
    const tangent = conveyorPath.getTangentAt(crateT).normalize()
    const quat = new THREE.Quaternion().setFromUnitVectors(
      new THREE.Vector3(1, 0, 0),  // crate's forward axis (+X)
      tangent
    )

    crate.position.copy(p)
    crate.quaternion.copy(quat)
  }


  controls?.update()
  renderer.render(scene, camera)
  updateOverlayPositions()
  updatePopupPositions()
}

function onResize() {
  if (!renderer || !camera) return
  const { clientWidth: w, clientHeight: h } = canvasWrap.value
  renderer.setSize(w, h)
  camera.aspect = w / h
  camera.updateProjectionMatrix()
}

function resetView() {
  camera.position.set(18, 8, 20)
  controls.target.set(10, 1.1, (MACHINE_COUNT - 1) * Z_SPACING * 0.5)
  controls.update()
}

onMounted(() => {
  initThree()
  window.addEventListener('resize', onResize)
  renderer.domElement.addEventListener('pointermove', onPointerMove)
  renderer.domElement.addEventListener('click', onClick)

  setPickHandler(async (pick) => {
    // Example: build a DB key from machine + section + part + instance
    const key = [
      `machine:${pick.machineIndex}`,
      `section:${pick.section || 'unknown'}`,
      `part:${pick.partId || pick.partName}`,
      pick.instanceId != null ? `inst:${pick.instanceId}` : null
    ].filter(Boolean).join('|')

    // TODO: fetch your data — pseudo-code:
    // const data = await db.getMetrics(key)
    // For demo, we’ll just show the key + coordinates:
    const info = `
    <div class="title">${pick.section ?? 'part'} • ${pick.machineId}</div>
    <div><b>ID:</b> ${key}</div>
    ${pick.instanceId != null ? `<div><b>Instance:</b> ${pick.instanceId}</div>` : ''}
    <div style="opacity:.7">at x:${pick.world.x.toFixed(2)} y:${pick.world.y.toFixed(2)} z:${pick.world.z.toFixed(2)}</div>
  `
    showPopupAt({ world: new THREE.Vector3(pick.world.x, pick.world.y, pick.world.z), html: info, machineIndex: pick.machineIndex, section: pick.section })
    return true
  })


  // set auto-hover tooltip for winder #3
  setSectionTooltip(2, 'winder', {
    text: 'Winder #3\nRPM: 1200\nAlarms: 0', auto: true
  })

  // show a tooltip explicitly until hidden
  setSectionTooltip(0, 'trash', { text: 'Trash 82% – please empty', show: true })

  // hide later
  hideSectionTooltip(0, 'trash')

  // move a tooltip to a custom anchor above the section (optional)
  setSectionTooltip(0, 'winder', {
    text: 'Service due in 2h',
    auto: true,
    anchor: { x: machines[0].anchors.winder.x, y: machines[0].anchors.winder.y + 0.4, z: machines[0].anchors.winder.z }
  })

  setSectionTooltip(10, 'winder', {
    text: 'Service due in 2h',
    auto: true,
    anchor: { x: machines[0].anchors.winder.x, y: machines[0].anchors.winder.y + 0.4, z: machines[0].anchors.winder.z }
  })
})
onBeforeUnmount(() => {
  cancelAnimationFrame(frameId)
  window.removeEventListener('resize', onResize)
  renderer?.domElement?.removeEventListener('pointermove', onPointerMove)
  renderer?.domElement?.removeEventListener('click', onClick)
  controls?.dispose()
  renderer?.dispose()
})
</script>

<style scoped>
.page {
  height: 100%;
  display: flex;
  flex-direction: column;
  background: #fff;
}

.toolbar {
  background: rgba(255, 255, 255, .9);
  border-bottom: 1px solid #e8ecef;
  color: #333;
}
</style>

<style>
.canvas-wrap {
  position: relative;
  overflow: hidden;
}

/* these are created dynamically, so they must be global or :deep() */
.overlay-layer {
  position: absolute;
  inset: 0;
  pointer-events: none;
  font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans", "Apple Color Emoji", "Segoe UI Emoji";
}

.tooltip {
  position: absolute;
  transform: translate(-50%, -110%);
  background: rgba(30, 41, 59, 0.92);
  color: #fff;
  padding: 6px 8px;
  border-radius: 8px;
  font-size: 12px;
  line-height: 1.2;
  white-space: nowrap;
  box-shadow: 0 6px 18px rgba(0, 0, 0, .15);
  pointer-events: none;
}

.tooltip::after {
  content: '';
  position: absolute;
  left: 50%;
  top: 100%;
  transform: translateX(-50%);
  border: 6px solid transparent;
  border-top-color: rgba(30, 41, 59, 0.92);
}

.badge {
  position: absolute;
  transform: translate(-50%, -70%);
  min-width: 28px;
  text-align: center;
  background: rgba(255, 255, 255, 0.96);
  color: #111;
  border: 1px solid #e5e7eb;
  border-radius: 999px;
  padding: 2px 8px;
  font-size: 12px;
  font-weight: 600;
  box-shadow: 0 4px 14px rgba(0, 0, 0, .08);
  pointer-events: none;
}
</style>
<style>
/* Ensure the page has height to give to the canvas */
html,
body,
#q-app {
  height: 100%;
}

.q-page,
.page {
  height: 100vh;
}

/* Canvas container overlays + sizing */
.canvas-wrap {
  position: relative;
  flex: 1;
  min-height: 300px;
  /* prevents 0-height edge cases */
  width: 100%;
  overflow: hidden;
}

/* Overlay styles (global so dynamically-created elements are styled) */
.overlay-layer {
  position: absolute;
  inset: 0;
  pointer-events: none;
}

.tooltip {
  position: absolute;
  transform: translate(-50%, -110%);
  /* …rest… */
}

.tooltip::after {
  /* … */
}

.badge {
  position: absolute;
  transform: translate(-50%, -70%);
  /* …rest… */
}

.overlay-ui-layer {
  position: absolute;
  inset: 0;
}

.popup {
  position: absolute;
  transform: translate(-50%, -110%);
  pointer-events: auto;
  background: #fff;
  color: #111;
  border: 1px solid #e5e7eb;
  border-radius: 10px;
  padding: 10px 12px;
  font-size: 12px;
  line-height: 1.3;
  box-shadow: 0 10px 24px rgba(0, 0, 0, .15);
  max-width: 220px;
}

.popup .title {
  font-weight: 700;
  margin-bottom: 4px;
}

.popup .close {
  position: absolute;
  top: 6px;
  right: 6px;
  border: 0;
  background: transparent;
  font-size: 14px;
  cursor: pointer;
  color: #6b7280;
}
</style>
