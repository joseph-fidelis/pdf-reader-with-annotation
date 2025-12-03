<template>
    <div class="thread-box absolute bg-white shadow-xl rounded-lg p-3 w-64 border border-gray-200 z-50"
        :style="position">
        <div class="flex justify-between items-center mb-2">
            <span class="font-semibold text-black text-sm">Comment Thread</span>
            <button @click="$emit('close')" class="text-lg text-red-600 cursor-pointer hover:text-red-800">
                ✖
            </button>
        </div>

        <!-- Comments -->
        <div class="mt-2 max-h-48 overflow-y-auto space-y-2 pr-2">
            <div v-for="comment in thread.comments" :key="comment.id" class="bg-gray-50 p-2 rounded border">
                <p class="text-sm text-gray-800">{{ comment.text }}</p>
                <span class="text-xs text-gray-500 mt-1 block">{{ comment.time }}</span>
            </div>
            
            <div v-if="thread.comments.length === 0" class="text-gray-500 text-sm italic p-2">
                No comments yet. Add the first one!
            </div>
        </div>

        <!-- Add Reply -->
        <div class="mt-3 flex">
            <input v-model="replyText" @keyup.enter="submitReply" 
                placeholder="Reply…" 
                class="flex-1 border border-gray-300 p-2 rounded-l text-black text-sm focus:outline-none focus:border-amber-500">
            <button @click="submitReply" 
                class="bg-amber-600 text-white px-3 rounded-r hover:bg-amber-700 text-sm font-medium">
                Send
            </button>
        </div>
    </div>
</template>

<script setup>
import { ref } from 'vue'

const props = defineProps({
    thread: {
        type: Object,
        required: true
    },
    position: {
        type: Object,
        default: () => ({ left: '100px', top: '100px' })
    }
})

const emit = defineEmits(['close', 'addReply'])

const replyText = ref('')

const submitReply = () => {
    if (replyText.value.trim()) {
        emit('addReply', props.thread, replyText.value)
        replyText.value = ''
    }
}
</script>

<style scoped>
.thread-box {
    box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
}

/* Custom scrollbar for comments */
::-webkit-scrollbar {
    width: 4px;
}

::-webkit-scrollbar-track {
    background: #f1f1f1;
    border-radius: 2px;
}

::-webkit-scrollbar-thumb {
    background: #d1d5db;
    border-radius: 2px;
}

::-webkit-scrollbar-thumb:hover {
    background: #9ca3af;
}
</style>