<template>
    <div v-if="comment" class="comment-item bg-gray-50 text-black rounded p-3 border-l-4 border-amber-600 cursor-pointer hover:bg-gray-100 transition-colors"
        @click="$emit('click')">
        <div class="flex justify-between text-xs mb-1">
            <span class="font-bold text-gray-700">{{ comment.author || 'Unknown' }}</span>
            <span class="text-gray-500">{{ comment.time || '' }}</span>
        </div>
        <p class="text-sm text-gray-800 text-left break-words whitespace-normal mb-1">{{ comment.text || '' }}</p>
        <div class="text-xs text-amber-600 font-medium mt-1">
            Page {{ comment.page || 1 }}
        </div>
    </div>
</template>

<script setup>
import { defineProps, defineEmits } from 'vue'

const props = defineProps({
    comment: {
        type: Object,
        default: () => ({})
    }
})

const emit = defineEmits(['click'])
</script>

<style scoped>
.comment-item {
    contain: content;
}
</style>