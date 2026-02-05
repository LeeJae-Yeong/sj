<script setup>
import { TresCanvas } from '@tresjs/core'
import { OrbitControls, Grid, TransformControls } from '@tresjs/cientos'
import { ref, shallowRef, watch, onMounted, onUnmounted } from 'vue'
import { TextureLoader } from 'three'

// 선택된 가구 (사이드바 선택 + 3D에서 클릭한 배치 가구)
const selectedFurniture = ref(null)

// 3D 씬에 배치된 가구 목록 (클릭 시 중앙에 추가)
const placedFurniture = ref([])

// 가구 목록 (의자, 책상 등 - GLB 연동 시 modelUrl 추가 가능)
const furnitureList = [
  { id: 'chair', name: '의자', icon: '🪑' },
  { id: 'desk', name: '책상', icon: '🪵' },
  { id: 'table', name: '테이블', icon: '🪑' },
  { id: 'sofa', name: '소파', icon: '🛋️' },
  { id: 'bed', name: '침대', icon: '🛏️' },
]

// 가구별 플레이스홀더 크기 [width, height, depth] (GLB 로드 전 임시)
const furnitureSizes = {
  chair: [0.5, 0.5, 0.5],
  desk: [1.2, 0.75, 0.6],
  table: [1, 0.75, 0.6],
  sofa: [1.8, 0.5, 0.8],
  bed: [2, 0.5, 1.2],
}

const furnitureColors = {
  chair: '#8b5a2b',
  desk: '#654321',
  table: '#a0522d',
  sofa: '#cd853f',
  bed: '#daa520',
}

function onSelectFurniture(item) {
  selectedFurniture.value = item
  const size = furnitureSizes[item.id] || [0.8, 0.5, 0.6]
  const height = size[1] / 2
  // 이미 중앙에 있는 개수만큼 살짝 밀어서 겹치지 않게 (클릭·선택 쉬워짐)
  const count = placedFurniture.value.length
  const offset = 1.2
  const x = (count % 3 - 1) * offset
  const z = Math.floor(count / 3) * offset
  placedFurniture.value.push({
    uuid: crypto.randomUUID(),
    typeId: item.id,
    name: item.name,
    position: [x, height, z],
    rotation: [0, 0, 0],
    size,
  })
}

// --- Step 3: TransformControls 및 삭제 ---
const selectedPlacedUuid = ref(null)      // 선택된 배치 가구 uuid
const selectedMeshRef = shallowRef(null) // 클릭한 메시(Three.Object3D)
const transformMode = ref('translate')    // 'translate' | 'rotate'
const isDraggingTransform = ref(false)    // 가구 드래그 중이면 Orbit 비활성화
const orbitControlsRef = ref(null)

function onFurnitureClick(obj, event) {
  event.stopPropagation?.()
  const list = event.intersections ?? event.intersects ?? []
  // 가구 Group 또는 그 자식 Mesh가 맞은 경우만 선택 (바닥이 같이 드래그되는 것 방지)
  const hit = list.find(
    (i) =>
      i.object?.userData?.furnitureUuid === obj.uuid ||
      i.object?.parent?.userData?.furnitureUuid === obj.uuid
  )
  const target = hit?.object?.userData?.furnitureUuid ? hit.object : hit?.object?.parent
  if (!target?.userData?.furnitureUuid) return
  selectedPlacedUuid.value = obj.uuid
  selectedMeshRef.value = target
}

function onTransformChange() {
  if (!selectedMeshRef.value || !selectedPlacedUuid.value) return
  const target = selectedMeshRef.value
  const item = placedFurniture.value.find((f) => f.uuid === selectedPlacedUuid.value)
  if (!item) return
  item.position = [target.position.x, target.position.y, target.position.z]
  item.rotation = [target.rotation.x, target.rotation.y, target.rotation.z]
}

function clearSelection() {
  selectedPlacedUuid.value = null
  selectedMeshRef.value = null
}

// TransformControls 드래그 중에는 OrbitControls 비활성화 (가구 드래그 시 화면이 같이 도는 현상 방지)
function onTransformMouseDown() {
  isDraggingTransform.value = true
  const orbit = orbitControlsRef.value?.instance?.value ?? orbitControlsRef.value?.instance
  if (orbit) orbit.enabled = false
}
function onTransformMouseUp() {
  isDraggingTransform.value = false
  const orbit = orbitControlsRef.value?.instance?.value ?? orbitControlsRef.value?.instance
  if (orbit) orbit.enabled = true
}

function deleteSelected() {
  if (!selectedPlacedUuid.value) return
  placedFurniture.value = placedFurniture.value.filter((f) => f.uuid !== selectedPlacedUuid.value)
  clearSelection()
}

function onKeyDown(e) {
  if ((e.key === 'Delete' || e.key === 'Backspace') && selectedPlacedUuid.value) {
    e.preventDefault()
    deleteSelected()
  }
}

onMounted(() => {
  window.addEventListener('keydown', onKeyDown)
})
onUnmounted(() => {
  window.removeEventListener('keydown', onKeyDown)
})

// --- Step 2: 도면 업로드 및 스케일링 ---
const planImageUrl = ref(null)
const planTexture = ref(null)
const planeScale = ref(1)
const scalePoints = ref([]) // 두 지점 클릭 시 [{x,y,z}, {x,y,z}]
const fileInputRef = ref(null)

const textureLoader = new TextureLoader()

watch(planImageUrl, (url) => {
  if (!url) {
    planTexture.value = null
    return
  }
  textureLoader.load(
    url,
    (tex) => {
      planTexture.value = tex
      tex.wrapS = tex.constructor.RepeatWrapping
      tex.wrapT = tex.constructor.RepeatWrapping
    },
    undefined,
    () => {
      planTexture.value = null
    }
  )
})

function onUploadClick() {
  fileInputRef.value?.click()
}

function onFileChange(e) {
  const file = e.target?.files?.[0]
  if (!file || !file.type.startsWith('image/')) return
  if (planImageUrl.value) URL.revokeObjectURL(planImageUrl.value)
  planImageUrl.value = URL.createObjectURL(file)
  scalePoints.value = []
  planeScale.value = 1
  e.target.value = ''
}

function distance3D(a, b) {
  return Math.hypot(b.x - a.x, b.y - a.y, b.z - a.z)
}

function onPlanClick(event) {
  // 바닥만 클릭했을 때 (가구 선택 해제하지 않고 스케일 포인트만 처리)
  const point = event.intersects?.[0]?.point ?? event.intersections?.[0]?.point
  if (!point) return
  const pos = { x: point.x, y: point.y, z: point.z }
  if (scalePoints.value.length >= 2) {
    scalePoints.value = [pos]
    return
  }
  scalePoints.value = [...scalePoints.value, pos]
  if (scalePoints.value.length === 2) {
    const d = distance3D(scalePoints.value[0], scalePoints.value[1])
    const actualM = window.prompt(
      `두 점 사이 거리: ${d.toFixed(2)} (현재 단위)\n실제 거리(m)를 입력하세요:`,
      '1'
    )
    const actual = parseFloat(actualM)
    if (Number.isFinite(actual) && actual > 0) {
      planeScale.value = actual / d
    }
  }
}

function clearScalePoints() {
  scalePoints.value = []
}
</script>

<template>
  <div class="flex h-full w-full bg-slate-900 text-slate-100">
    <!-- 왼쪽: 가구 리스트 사이드바 -->
    <aside class="w-56 shrink-0 border-r border-slate-700 bg-slate-800 p-4">
      <h2 class="mb-4 text-lg font-semibold">가구</h2>
      <ul class="space-y-2">
        <li
          v-for="item in furnitureList"
          :key="item.id"
          class="flex cursor-pointer items-center gap-3 rounded-lg px-3 py-2 transition hover:bg-slate-700"
          :class="{ 'bg-slate-600': selectedFurniture?.id === item.id }"
          @click="onSelectFurniture(item)"
        >
          <span class="text-2xl">{{ item.icon }}</span>
          <span>{{ item.name }}</span>
        </li>
      </ul>

      <!-- Step 2: 도면 업로드 -->
      <div class="mt-6 border-t border-slate-600 pt-4">
        <h3 class="mb-2 text-sm font-semibold text-slate-300">도면</h3>
        <input
          ref="fileInputRef"
          type="file"
          accept="image/*"
          class="hidden"
          @change="onFileChange"
        />
        <button
          type="button"
          class="w-full rounded-lg bg-slate-600 px-3 py-2 text-sm transition hover:bg-slate-500"
          @click="onUploadClick"
        >
          📁 도면 이미지 업로드
        </button>
        <p v-if="planImageUrl" class="mt-2 text-xs text-slate-400">
          도면을 올린 뒤 바닥에서 두 점을 클릭하고, 실제 거리(m)를 입력하세요.
        </p>
        <button
          v-if="scalePoints.length > 0"
          type="button"
          class="mt-2 w-full rounded-lg bg-slate-700 px-3 py-1 text-xs hover:bg-slate-600"
          @click="clearScalePoints"
        >
          마커 지우기
        </button>
      </div>
    </aside>

    <!-- 중앙: 3D 캔버스 (도면 바닥 + 그리드, OrbitControls) -->
    <main class="flex-1 min-w-0">
      <TresCanvas
        clear-color="#0f172a"
        shadows
        alpha
        class="h-full w-full"
        @pointer-missed="clearSelection"
      >
        <TresPerspectiveCamera :position="[8, 8, 8]" :fov="45" :near="0.1" :far="1000" />
        <OrbitControls
          ref="orbitControlsRef"
          :enabled="!isDraggingTransform"
          enable-damping
          :damping-factor="0.05"
        />

        <!-- Step 3: 선택한 가구에 TransformControls (이동/회전), 드래그 중에는 Orbit 비활성화 -->
        <TransformControls
          v-if="selectedMeshRef"
          :object="selectedMeshRef"
          :mode="transformMode"
          @object-change="onTransformChange"
          @mouse-down="onTransformMouseDown"
          @mouse-up="onTransformMouseUp"
        />

        <!-- 조명 -->
        <TresAmbientLight :intensity="0.6" />
        <TresDirectionalLight :position="[10, 10, 5]" :intensity="1" cast-shadow />

        <!-- 바닥 + 그리드 스케일 그룹 (도면 치수 맞추기 시 전체 확대) -->
        <TresGroup :scale="[planeScale, planeScale, planeScale]">
          <!-- 바닥 Plane (도면 텍스처, 클릭으로 스케일 두 점 지정) -->
          <TresMesh
            :rotation="[-Math.PI / 2, 0, 0]"
            :position="[0, 0, 0]"
            receive-shadow
            @click="onPlanClick"
          >
            <TresPlaneGeometry :args="[20, 20]" />
            <TresMeshStandardMaterial
              :color="planTexture ? '#ffffff' : '#334155'"
              :map="planTexture"
            />
          </TresMesh>
          <Grid :position="[0, 0.01, 0]" :args="[20, 20]" section-size="2" cell-size="0.5" />
        </TresGroup>

        <!-- Step 2: 스케일용 클릭 지점 마커 (빨간 점, 스케일 반영) -->
        <TresMesh
          v-for="(pt, i) in scalePoints"
          :key="i"
          :position="[pt.x * planeScale, pt.y * planeScale, pt.z * planeScale]"
        >
          <TresSphereGeometry :args="[0.15, 16, 16]" />
          <TresMeshBasicMaterial color="#ef4444" />
        </TresMesh>

        <!-- 배치된 가구 (Group으로 감싸 userData 설정, 바닥과 구분해 가구만 드래그) -->
        <TresGroup
          v-for="obj in placedFurniture"
          :key="obj.uuid"
          :position="obj.position"
          :rotation="obj.rotation"
          :user-data="{ furnitureUuid: obj.uuid }"
          @click="(e) => onFurnitureClick(obj, e)"
          @pointer-down="(e) => onFurnitureClick(obj, e)"
        >
          <TresMesh cast-shadow receive-shadow>
            <TresBoxGeometry :args="obj.size" />
            <TresMeshStandardMaterial :color="furnitureColors[obj.typeId] || '#888'" />
          </TresMesh>
        </TresGroup>
      </TresCanvas>
    </main>

    <!-- 오른쪽: 선택한 가구 속성 조절 (Step 3: 이동/회전/삭제) -->
    <aside class="w-64 shrink-0 border-l border-slate-700 bg-slate-800 p-4">
      <h2 class="mb-4 text-lg font-semibold">속성</h2>

      <!-- 3D에서 선택한 배치 가구 -->
      <div v-if="selectedPlacedUuid" class="space-y-4">
        <p class="text-sm text-slate-300">
          선택된 가구: <strong>{{ (placedFurniture.find(f => f.uuid === selectedPlacedUuid) || {}).name }}</strong>
        </p>
        <div class="flex gap-2">
          <button
            type="button"
            class="rounded px-3 py-1.5 text-sm transition"
            :class="transformMode === 'translate' ? 'bg-sky-600 text-white' : 'bg-slate-600 hover:bg-slate-500'"
            @click="transformMode = 'translate'"
          >
            이동
          </button>
          <button
            type="button"
            class="rounded px-3 py-1.5 text-sm transition"
            :class="transformMode === 'rotate' ? 'bg-sky-600 text-white' : 'bg-slate-600 hover:bg-slate-500'"
            @click="transformMode = 'rotate'"
          >
            회전
          </button>
        </div>
        <button
          type="button"
          class="w-full rounded-lg bg-red-900/80 px-3 py-2 text-sm text-red-200 transition hover:bg-red-800"
          @click="deleteSelected"
        >
          삭제 (Delete 키)
        </button>
      </div>

      <!-- 사이드바에서 선택한 가구 (배치 전) -->
      <div v-else-if="selectedFurniture" class="space-y-4">
        <p class="text-sm text-slate-300">
          선택: <strong>{{ selectedFurniture.name }}</strong>
        </p>
        <p class="text-xs text-slate-400">
          클릭하면 3D 화면에 추가됩니다. <strong>배치된 가구(박스)를 3D에서 클릭</strong>하면 축이 나타나고, 드래그로 이동·회전할 수 있습니다.
        </p>
        <p class="text-xs text-slate-500">
          배치된 가구: {{ placedFurniture.length }}개
        </p>
      </div>
      <div v-else class="text-sm text-slate-500">
        가구를 선택하거나 배치하면 여기에 속성이 표시됩니다.
      </div>
    </aside>
  </div>
</template>
