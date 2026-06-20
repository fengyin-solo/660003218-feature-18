<template>
  <div class="bg-slate-800 rounded-lg p-4 border border-slate-700">
    <h3 class="text-sm font-bold text-slate-400 mb-3">分子数据库 ({{ store.molecules.length }})</h3>
    <input v-model="store.searchQuery" @input="onSearch" placeholder="搜索分子名/类别/SMILES..." class="w-full bg-slate-900 border border-slate-600 rounded-lg px-3 py-1.5 text-sm mb-3 focus:outline-none focus:border-cyan-500" />
    <select v-model="store.selectedCategory" @change="onCategoryChange" class="w-full bg-slate-900 border border-slate-600 rounded-lg px-3 py-1.5 text-sm mb-3 focus:outline-none focus:border-cyan-500">
      <option value="">全部类别</option>
      <option v-for="cat in store.allCategories" :key="cat" :value="cat">{{ cat }}</option>
    </select>
    <div ref="listContainerRef" @scroll="onScroll" class="space-y-1 max-h-96 overflow-y-auto">
      <div v-for="mol in store.filteredMolecules" :key="mol.id" @click="handleSelectMolecule(mol)"
        :class="['cursor-pointer p-2 rounded-lg border transition-all', store.currentMolecule?.id === mol.id ? 'border-cyan-500 bg-cyan-900/30' : 'border-slate-700 bg-slate-900 hover:border-slate-500']">
        <div class="flex items-center justify-between">
          <span class="text-sm font-bold text-slate-200">{{ mol.name }}</span>
          <span class="text-xs px-1.5 py-0.5 rounded bg-slate-700 text-slate-400">{{ mol.category }}</span>
        </div>
        <div class="text-xs text-slate-500 mt-1 font-mono">{{ mol.formula }} · MW {{ mol.mw }}</div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, watch, nextTick } from 'vue'
import { useMoleculeStore } from '../store/molecule'
import type { MoleculeData } from '../types'

const store = useMoleculeStore()
const listContainerRef = ref<HTMLDivElement | null>(null)
const saveScrollTimer = ref<number | null>(null)

function onScroll() {
  if (saveScrollTimer.value) {
    window.clearTimeout(saveScrollTimer.value)
  }
  saveScrollTimer.value = window.setTimeout(() => {
    if (listContainerRef.value) {
      store.saveScrollPosition(listContainerRef.value.scrollTop)
      store.saveListContext()
    }
  }, 80)
}

function restoreScrollPosition() {
  nextTick(() => {
    setTimeout(() => {
      if (listContainerRef.value && store.scrollPosition > 0) {
        listContainerRef.value.scrollTop = store.scrollPosition
      }
    }, 16)
  })
}

function onCategoryChange() {
  store.scrollPosition = 0
  store.saveScrollPosition(0)
  store.setCategory(store.selectedCategory)
  store.saveListContext()
}

function onSearch() {
  store.scrollPosition = 0
  store.saveScrollPosition(0)
  store.searchMolecules(store.searchQuery)
  store.saveListContext()
}

function handleSelectMolecule(mol: MoleculeData) {
  if (listContainerRef.value) {
    store.saveScrollPosition(listContainerRef.value.scrollTop)
  }
  store.saveListContext()
  store.selectMolecule(mol)
}

watch(
  () => [store.molecules.length, store.filteredMolecules.length],
  () => {
    if (store.molecules.length > 0 && 
        (store.scrollPosition > 0 || store.searchQuery || store.selectedCategory)) {
      restoreScrollPosition()
    }
  }
)

onMounted(() => {
  if (store.molecules.length > 0 && 
      (store.scrollPosition > 0 || store.searchQuery || store.selectedCategory)) {
    restoreScrollPosition()
  }
})
</script>
