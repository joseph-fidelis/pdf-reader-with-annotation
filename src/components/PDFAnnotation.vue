<template>
    <div class="flex flex-col h-screen w-screen bg-white fixed inset-0 overflow-hidden">
        <!-- Top navigation -->
        <div class="flex justify-between items-center px-5 py-3 bg-white">
            <div class="flex items-center gap-2">
                <h2 class="text-black font-semibold text-2xl">Title of Document</h2>
            </div>

            <div class="flex items-center gap-2"></div>

            <div class="flex items-center gap-2">
                <div v-if="pdf"
                    class="px-3 py-1 bg-amber-600 h-11 justify-items-center text-white rounded-lg cursor-pointer flex justify-center items-center">
                    Comments
                </div>
                <div v-if="pdf"
                    class="px-3 py-1 bg-amber-600 h-11 justify-items-center text-white rounded-lg cursor-pointer flex justify-center items-center">
                    Reject
                </div>
                <div class="px-3 py-1 bg-amber-600 h-11 justify-items-center text-white rounded-lg cursor-pointer flex justify-center items-center"
                    v-if="pdf">
                    Approve
                </div>
            </div>
        </div>

        <!-- Main content -->
        <div class="flex flex-1 overflow-hidden">
            <!-- Thumbnail sidebar -->
            <div :class="['flex flex-col bg-white transition-all duration-300 thumbnail-container',
                uiState.showThumbnails ? 'w-48' : 'w-10'
            ]">
                <div class="flex justify-between items-center px-3 py-3 text-black">
                    <h3 class="text-lg font-bold" v-show="uiState.showThumbnails">Pages</h3>
                </div>

                <div v-if="uiState.showThumbnails" class="flex-1 overflow-y-auto p-2">
                    <PdfThumbnail v-for="pageNum in pages" :key="pageNum" :page-num="pageNum" :pdfSrc="pdf"
                        :is-active="pageNum === pdfState.page" @click="goToPage(pageNum)" />
                </div>
            </div>

            <!-- Main PDF viewer -->
            <div class="flex flex-col flex-1 p-5 overflow-auto relative pdf-viewer">
                <!-- Loading state -->
                <div v-if="pdfState.loading"
                    class="absolute inset-0 flex items-center justify-center bg-white bg-opacity-80 z-10">
                    <div class="text-lg text-gray-600">Loading PDF...</div>
                </div>

                <!-- PDF container -->
                <div class="flex-1 flex justify-center items-center bg-white rounded shadow p-5 overflow-auto relative"
                    @click="handlePdfClick" ref="pdfContainer">

                    <!-- Use a wrapper div for proper sizing -->
                    <div class="w-full h-full relative">
                        <VuePDF :pdf="pdf" :page="pdfState.page" @loaded="onPageLoaded" fit-parent :text-layer="true" :scale="1.0"
                            :annotation-layer="true" class="max-w-full max-h-full" />

                        <!-- Thread markers -->
                        <!-- <ThreadMarker v-for="thread in pageThreads" :key="thread?.id || 'unknown'" :thread="thread"
                            :is-active="uiState.activeThreadId === thread?.id" @click="toggleThread(thread?.id)" /> -->
                    </div>
                </div>

                <!-- Floating thread boxes -->
                <FloatingThreadBox v-for="thread in pageThreads" v-if="thread && uiState.activeThreadId === thread.id"
                    :key="'thread-box-' + thread.id" :thread="thread" :position="getThreadBoxPosition(thread)"
                    @close="uiState.activeThreadId = null" @add-reply="addReply" />

                <!-- Floating Pagination -->
                <div class="absolute bottom-4 left-1/2 transform -translate-x-1/2 flex justify-center items-center">
                    <div class="flex flex-row gap-4 items-center">
                        <!-- Page Navigation -->
                        <div class="flex flex-row gap-2 backdrop-blur-md bg-white rounded-3xl shadow p-3 z-50 justify-center items-center">
                            <div @click="goToPreviousPage" :class="[
                                'px-3 text-black text-2xl rounded-3xl select-none',
                                pdfState.page > 1 ? 'cursor-pointer hover:bg-gray-100' : 'opacity-50 cursor-not-allowed'
                            ]">
                                &lt;
                            </div>

                            <span class="font-medium text-gray-700">
                                {{ pdfState.page }}/{{ pdfState.numPages }}
                            </span>

                            <div @click="goToNextPage" :class="[
                                'px-3 text-black text-2xl rounded-3xl select-none',
                                pdfState.page < pdfState.numPages ? 'cursor-pointer hover:bg-gray-100' : 'opacity-50 cursor-not-allowed'
                            ]">
                                &gt;
                            </div>
                        </div>

                        <!-- Comment Button -->
                        <div
                            class="px-4 py-3 text-black text-lg rounded-3xl cursor-pointer backdrop-blur-lg bg-white shadow p-3 z-50">
                            Comment
                        </div>
                    </div>
                </div>
            </div>

            <!-- Comments sidebar -->
            <div :class="['flex flex-col border-l transition-all duration-300 comments-sidebar',
                uiState.showComments ? 'w-64' : 'w-10'
            ]">
                <div class="flex justify-between items-center px-4 py-3 text-black">
                    <h3 class="text-lg font-bold" v-show="uiState.showComments">Comments</h3>
                    <button @click="toggleComments" class="px-2 py-1 rounded text-xs text-black">
                        {{ uiState.showComments ? '▶' : '◀' }}
                    </button>
                </div>

                <div v-if="uiState.showComments" class="flex flex-col flex-1 p-4">
                    <!-- Comments list -->
                    <div class="flex-1 overflow-y-auto space-y-3">
                        <CommentItem v-for="comment in comments" :key="comment?.id || 'unknown'" :comment="comment"
                            @click="goToPage(comment?.page || 1)" />
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref, computed, reactive, onMounted, watch, nextTick } from 'vue'
import { VuePDF, usePDF } from '@tato30/vue-pdf'
import PdfThumbnail from './PdfThumbnail.vue'
import ThreadMarker from './ThreadMarker.vue'
import FloatingThreadBox from './FloatingThreadBox.vue'
import CommentItem from './CommentItem.vue'

// Props
const props = defineProps({
    pdfSrc: {
        type: String,
        required: true
    }
})

// Reactive state
const pdfState = reactive({
    page: 1,
    numPages: 92,
    loading: false
})

const uiState = reactive({
    showThumbnails: true,
    showComments: true,
    activeThreadId: null
})

// Refs
const pdfContainer = ref(null)
const comments = ref([])

// Use Map for faster thread lookups
const threads = ref(new Map())

// PDF loading
// const pdfUrl = ref(props.pdfSrc || './37342.pdf')
const pdfUrl = ref(props.pdfSrc || 'https://raw.githubusercontent.com/mozilla/pdf.js/ba2edeae/web/compressed.tracemonkey-pldi-09.pdf')
const { pdf } = usePDF(pdfUrl)

// Computed properties
const pages = computed(() =>
    Array.from({ length: pdfState.numPages || 0 }, (_, i) => i + 1)
)

const pageThreads = computed(() => {
    if (!threads.value) return []
    return Array.from(threads.value.values())
        .filter(t => t && t.page === pdfState.page)
})

// Methods
// const loadPdf = async () => {
//     try {
//         pdfState.loading = true

//         // The usePDF composable might load asynchronously
//         // Wait a moment for it to load
//         // await new Promise(resolve => setTimeout(resolve, 1000))

//         // Check if pdf.value is available and has page count
//         if (pdf.value) {
//             // Try different property names that might contain page count
//             console.log("PDF_INFO", pdf.value)
//             const numPages = pdf.value.numPages || 
//                            pdf.value._pdfInfo?.numPages || 
//                            pdf.value.__pdfInfo?.numPages ||
//                            (await pdf.value.getPageCount?.()) || 
//                            1000

//             pdfState.numPages = numPages
//         } else {
//             // Fallback if PDF isn't loaded yet
//             pdfState.numPages = 1000
//         }

//         console.log(`PDF page count: ${pdfState.numPages}`)

//         // Initialize with demo data

//     } catch (error) {
//         console.error('Failed to load PDF:', error)
//         pdfState.numPages = 1000
//     } finally {
//         pdfState.loading = false
//     }
// }

const initializeDemoData = () => {
    // Clear existing data
    threads.value.clear()

    // Add some demo threads with safe IDs
    const thread1 = {
        id: 1,
        page: 1,
        x: 100,
        y: 150,
        comments: [
            { id: 101, text: 'This needs review', time: '10:30 AM' }
        ],
        newReply: ''
    }

    const thread2 = {
        id: 2,
        page: 2,
        x: 200,
        y: 250,
        comments: [
            { id: 201, text: 'Check this section', time: '11:45 AM' },
            { id: 202, text: 'Will do', time: '12:15 PM' }
        ],
        newReply: ''
    }

    threads.value.set(1, thread1)
    threads.value.set(2, thread2)

    // Add demo comments
    comments.value = [
        { id: 1, page: 1, author: 'John', time: '10:30 AM', text: 'Please review the first section' },
        { id: 2, page: 2, author: 'Jane', time: '11:45 AM', text: 'Check the calculations here' },
        { id: 3, page: 3, author: 'Mike', time: '1:20 PM', text: 'this is the first' }
    ]
}

// Navigation
const goToPage = (pageNum) => {
    const pageNumber = parseInt(pageNum)
    if (!isNaN(pageNumber) && pageNumber >= 1 && pageNumber <= pdfState.numPages) {
        pdfState.page = pageNumber
        uiState.activeThreadId = null
    }
}

const goToPreviousPage = () => {
    if (pdfState.page > 1) {
        goToPage(pdfState.page - 1)
    }
}

const goToNextPage = () => {
    if (pdfState.page < pdfState.numPages) {
        goToPage(pdfState.page + 1)
    }
}

// UI controls
const toggleComments = () => {
    uiState.showComments = !uiState.showComments
}

// Thread management
const handlePdfClick = (e) => {
    // Don't create new thread if clicking on existing thread marker
    if (e.target.classList.contains('thread-marker') ||
        e.target.closest('.thread-marker')) {
        return
    }

    // Don't create thread if clicking on thread box
    if (e.target.closest('.thread-box')) {
        return
    }

    const container = e.currentTarget
    const rect = container.getBoundingClientRect()

    const x = e.clientX - rect.left
    const y = e.clientY - rect.top

    createThread(x, y)
}

const createThread = (x, y) => {
    const id = Date.now()
    const thread = {
        id,
        page: pdfState.page,
        x,
        y,
        comments: [],
        newReply: ''
    }

    threads.value.set(id, thread)
    uiState.activeThreadId = id
}

const toggleThread = (id) => {
    console.log("Thread Id", id);
    uiState.activeThreadId = uiState.activeThreadId === id ? null : id

}

const addReply = (thread, replyText) => {
    if (!replyText?.trim() || !thread) return

    const updatedThread = {
        ...thread,
        comments: [
            ...(thread.comments || []),
            {
                id: Date.now(),
                text: replyText.trim(),
                time: new Date().toLocaleTimeString()
            }
        ],
        newReply: ''
    }

    threads.value.set(thread.id, updatedThread)
}

const getThreadBoxPosition = (thread) => {
    const boxWidth = 260
    const boxHeight = 200

    if (!pdfContainer.value || !thread) return { left: '100px', top: '100px' }

    const containerRect = pdfContainer.value.getBoundingClientRect()

    let left = (thread.x || 0) + 30
    let top = (thread.y || 0) - 20

    // Prevent right overflow
    if (left + boxWidth > containerRect.width - 50) {
        left = (thread.x || 0) - boxWidth - 20
    }

    // Prevent left overflow
    if (left < 10) {
        left = 10
    }

    // Prevent bottom overflow
    if (top + boxHeight > containerRect.height - 50) {
        top = containerRect.height - boxHeight - 50
    }

    // Prevent top overflow
    if (top < 10) {
        top = 10
    }

    return {
        left: `${left}px`,
        top: `${top}px`
    }
}


const onPageLoaded = () => {
    console.log(`Page ${pdfState.page} loaded`)
}

// Lifecycle
onMounted(() => {
    initializeDemoData()
})

// Watchers
watch(() => pdfState.page, (newPage) => {
    // Reset active thread when page changes
    uiState.activeThreadId = null
})
</script>

<style scoped>
.thumbnail-container {
    contain: layout style paint;
}

.pdf-viewer {
    contain: content;
}

.comments-sidebar {
    contain: layout;
}

/* Thread marker styles */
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