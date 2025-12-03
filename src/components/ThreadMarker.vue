<template>
    <div v-if="thread" :class="['thread-marker', { active: isActive }]"
        :style="{ top: (thread.y || 0) + 'px', left: (thread.x || 0) + 'px' }"
        @click="$emit('click')"
        :title="(thread.comments?.length || 0) + ' comment(s)'">
        <div v-if="thread.comments?.length > 0" class="absolute -top-1 -right-1 bg-red-500 text-white text-xs rounded-full w-4 h-4 flex items-center justify-center">
            {{ thread.comments.length }}
        </div>
    </div>
</template>

<script setup>
import { defineProps, defineEmits } from 'vue'

const props = defineProps({
    thread: {
        type: Object,
        default: () => ({})
    },
    isActive: {
        type: Boolean,
        default: false
    }
})

const emit = defineEmits(['click'])
</script>

<style scoped>
.thread-marker {
    position: absolute;
    width: 20px;
    height: 20px;
    background-color: #fbbf24;
    border: 2px solid #d97706;
    border-radius: 50%;
    cursor: pointer;
    transform: translate(-50%, -50%);
    transition: transform 0.2s, box-shadow 0.2s;
    z-index: 10;
}

.thread-marker:hover {
    transform: translate(-50%, -50%) scale(1.2);
    box-shadow: 0 0 10px rgba(251, 191, 36, 0.5);
}

.thread-marker.active {
    background-color: #f59e0b;
    border-color: #b45309;
    box-shadow: 0 0 15px rgba(245, 158, 11, 0.7);
}
</style>