<template>
    <div :class="['relative mb-3 cursor-pointer border-2 rounded overflow-hidden transition-all',
        isActive ? 'border-amber-600 shadow-md' : 'border-transparent hover:border-gray-300'
    ]" @click="$emit('click')">
        <div class="absolute top-1 left-1 bg-black bg-opacity-70 text-white text-xs px-2 py-0.5 rounded z-10">
            {{ pageNum }}
        </div>
        <VuePDF :pdf="pdfSrc" :page="pageNum" :scale="0.2" class="w-full" />
    </div>
</template>

<script setup>
import { VuePDF } from '@tato30/vue-pdf'
import { inject } from 'vue'

defineProps({
    pageNum: {
        type: Number,
        required: true
    },
    isActive: {
        type: Boolean,
        default: false
    },
    pdfSrc: {
        type: String,
        required: true
    }
})

defineEmits(['click'])


</script>

<style scoped>
.container {
    contain: layout style paint;
}
</style>