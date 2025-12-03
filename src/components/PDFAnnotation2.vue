<template>
    <div class="flex flex-col h-screen w-screen bg-white fixed inset-0 overflow-hidden">

        <!-- Top navigation -->
        <div class="flex justify-between items-center px-5 py-3 bg-white">
            <div class="flex items-center gap-2 ">
                <h2 class="text-black font-semibold text-2xl">Title of Document</h2>
            </div>

            <div class="flex items-center gap-2"></div>

            <div class="flex items-center gap-2">
                <div  v-if="pdf"
                    class="px-3 py-1 bg-amber-600 h-11 justify-items-center text-white rounded-lg cursor-pointer flex justify-center items-center">
                    Comments
                </div>
                <div  v-if="pdf"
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
            <div :class="['flex flex-col bg-white   transition-all duration-300',
                showThumbnails ? '' : 'w-10'
            ]">

                <div class="flex justify-start items-center px-3 py-3  text-black">
                    <h3 class="text-lg font-bold">Pages</h3>
                </div>

                <div v-if="showThumbnails" class="flex-1 overflow-y-auto p-2">
                    <div v-for="pageNum in pages" :key="`thumb-${pageNum}`" @click="goToPage(pageNum)" :class="['relative mb-3 cursor-pointer border-2 rounded overflow-hidden',
                        pageNum === page ? 'border-amber-600' : 'border-transparent'
                    ]">

                        <div
                            class="absolute top-1 left-1 bg-black bg-opacity-70 text-white text-xs px-2 py-0.5 rounded">
                            {{ pageNum }}
                        </div>

                        <VuePDF :pdf="pdf" :page="pageNum" :scale="0.2" class="w-full" />
                    </div>
                </div>
            </div>

            <!-- Main PDF viewer -->
            <div class="flex flex-col flex-1 p-5 overflow-auto relative">

                <div class="flex-1 flex justify-center items-start bg-white rounded shadow p-5 overflow-auto relative" 
                    @mouseup="handleTextSelection" >
                    <VuePDF :pdf="pdf" :page="page" @loaded="onPageLoaded" class="w-full" fit-parent :scale="1.0" ref="pdfContainer"
                        text-layer :annotation-layer="true" />
                </div>

                <!-- Thread Marker-->
                     <div v-for="t in threads.filter(t => t.page === page)" :key="t.id"
                        class="absolute w-5 h-5 bg-yellow-400 border border-yellow-600 rounded-full cursor-pointer"
                        :style="{ top: t.y + 'px', left: t.x + 'px' }" @click.stop="toggleThread(t.id)">
                    </div> 

                    <!-- Floating thread box -->
                    <div v-for="t in threads.filter(t => t.page === page)" :key="'thread-' + t.id">

                        <div v-if="activeThreadId === t.id"
                            class="absolute bg-white shadow-xl rounded-lg p-3 w-64 border border-gray-200"
                            :style="getThreadBoxPosition(t)">
                            <div class="flex justify-between">
                                <span class="font-semibold text-black">Comment Thread</span>
                                <div class="text-lg text-red-600 cursor-pointer" @click="activeThreadId = null">✖</div>
                            </div>

                            <!-- Comments -->
                            <div class="mt-3 max-h-48 overflow-y-auto space-y-2">
                                <div v-for="c in t.comments" :key="c.id" class="bg-gray-100 p-2 rounded">
                                    <p class="text-sm text-gray-800">{{ c.text }}</p>
                                    <span class="text-xs text-gray-500">{{ c.time }}</span>
                                </div>
                            </div>

                            <!-- Add Reply -->
                            <div class="mt-3 flex">
                                <input v-model="t.newReply" placeholder="Reply…" class="flex-1 border p-2 rounded-l text-black" />
                                <button @click="addReply(t)" class="bg-amber-600 text-white px-3 rounded-r">
                                    Send
                                </button>
                            </div>
                        </div>
                    </div>

                <!-- Floating Pagination -->
                <div class="absolute bottom-4 left-1/2 transform -translate-x-1/2 
                flex justify-center items-center gap-2 backdrop-blur-md
                bg-white rounded-3xl shadow p-3 z-50">
                    <div @click="page > 1 && goToPage(page - 1)" :class="[
                        'px-3 text-black text-2xl rounded-3xl select-none',
                        page > 1 ? 'cursor-pointer hover:bg-gray-100' : 'opacity-50 cursor-not-allowed'
                    ]">
                        &lt;
                    </div>

                    <span class="font-medium text-gray-700">
                        {{ page }}/{{ numPages }}
                    </span>

                    <div @click="page < numPages && goToPage(page + 1)" :class="[
                        'px-3 text-black text-2xl rounded-3xl select-none',
                        page < numPages ? 'cursor-pointer hover:bg-gray-100' : 'opacity-50 cursor-not-allowed'
                    ]">
                        &gt;
                    </div>
                </div>
            </div>

            <!-- Comments sidebar -->
            <div :class="['flex flex-col border-l  transition-all duration-300',
                showComments ? 'w-64' : 'w-10'
            ]">

                <div class="flex justify-between items-center px-4 py-3  text-black ">
                    <h3 class="text-lg font-bold">Comments</h3>
                    <div @click="showComments = !showComments" class="px-2 py-1  rounded text-xs text-black">
                        {{ showComments ? '▶' : '◀' }}
                    </div>
                </div>

                <div v-if="showComments" class="flex flex-col flex-1 p-4 text-white">

                    <div class="flex-1 overflow-y-auto space-y-3">
                        <div v-for="comment in comments" :key="comment.id"
                            class="bg-gray-100 text-black rounded p-3 border-l-4 border-amber-600 cursor-pointer"
                            @click="goToPage(comment.page)">

                            <div class="flex justify-between text-xs mb-1">
                                <span class="font-bold text-gray-700">{{ comment.author }}</span>
                                <span class="text-gray-500">{{ comment.time }}</span>
                            </div>

                            <p class="text-sm text-gray-800 text-left wrap-break-word whitespace-normal">{{ comment.text
                            }}</p>
                        </div>
                    </div>

                    
                </div>
            </div>

        </div>
    </div>
</template>


<script setup>
import { ref, computed, watch, onMounted, nextTick} from 'vue'
import { VuePDF, usePDF } from '@tato30/vue-pdf'
import '@tato30/vue-pdf/style.css'
import { annotationEventsHandler } from '@tato30/vue-pdf/src/components/utils/annotations.js'

const { pdf } = usePDF('https://raw.githubusercontent.com/mozilla/pdf.js/ba2edeae/web/compressed.tracemonkey-pldi-09.pdf')
// Props
const props = defineProps({
    pdfSrc: {
        type: String,
        required: true
    }
})

// State

const numPages = ref(0)
const page = ref(1)
const jumpToPage = ref(1)
const zoom = ref(1)
const rotate = ref(0)
const showThumbnails = ref(true)
const showComments = ref(true)
const newComment = ref('')
const comments = ref([])
const loading = ref(false)
const threads = ref([])  // Each thread: { id, page, x, y, comments: [...] }

const activeThreadId = ref(null)

const pdfContainer = ref(null);
// Computed
const pages = computed(() => {
    return Array.from({ length: numPages.value }, (_, i) => i + 1)
})

const pageComments = computed(() => {
    return comments.value.filter(comment => comment.page === page.value)
})

// Methods
const loadPdf = async () => {
    
    try {
        // loading.value = true
        // setTimeout(() => {
        //     numPages.value = 10
        //     loading.value = false
        // }, 0)
        numPages.value = 10
    } catch (error) {
        console.error('Failed to load PDF:', error)
        loading.value = false
    }
}

const goToPage = (pageNum) => {
    if (pageNum >= 1 && pageNum <= numPages.value) {
        page.value = pageNum
        jumpToPage.value = pageNum
    }
}


const zoomIn = () => {
    zoom.value = Math.min(zoom.value + 0.1, 3)
}

const zoomOut = () => {
    zoom.value = Math.max(zoom.value - 0.1, 0.5)
}

const onPageLoaded = () => {
    console.log(`Page ${page.value} loaded`)
}



const onPdfClick = (e) => {
    const container = e.currentTarget
    const rect = container.getBoundingClientRect()

    const x = e.clientX - rect.left
    const y = e.clientY - rect.top

    // Create a new comment thread
    const id = Date.now()

    threads.value.push({
        id,
        page: page.value,
        x,
        y,
        comments: []
    })

    activeThreadId.value = id
}

const handleTextSelection = async () => {
    await nextTick()

    const selection = window.getSelection()
    if (!selection.rangeCount) return

    const range = selection.getRangeAt(0)
    const selectedText = selection.toString().trim()
    if (!selectedText) return

    // Get the VuePDF instance
    const vuePdfInstance = pdfContainer.value?.$el || pdfContainer.value

    // Find the current page's canvas
    const canvas = vuePdfInstance?.querySelector(`canvas`)
    if (!canvas) return

    const canvasRect = canvas.getBoundingClientRect()
    const selRect = range.getBoundingClientRect()

    const relativeRect = {
        x: selRect.left - canvasRect.left,
        y: selRect.top - canvasRect.top,
        width: selRect.width,
        height: selRect.height,
        text: selectedText
    }

    console.log('Selection:', { selectedText, relativeRect })

    // Create thread at center of selection
    const centerX = relativeRect.x + relativeRect.width / 2
    const centerY = relativeRect.y + relativeRect.height / 2

    const newThreadId = Date.now()
    threads.value.push({
        id: newThreadId,
        page: page.value,
        x: centerX,
        y: centerY,
        annotationText: selectedText,
        comments: []
    })

    activeThreadId.value = newThreadId
    selection.removeAllRanges()
}

const toggleThread = (id) => {
    activeThreadId.value = activeThreadId.value === id ? null : id
}

const addReply = (thread) => {
    if (!thread.newReply?.trim()) return

    thread.comments.push({
        id: Date.now(),
        text: thread.newReply,
        time: new Date().toLocaleTimeString()
    })

    thread.newReply = ""

    console.log("Threads",threads.value);
}

const getThreadBoxPosition = (t) => {
    const boxWidth = 260
    const boxHeight = 200

    let left = t.x + 30
    let top = t.y - 20

    // Prevent right overflow
    if (left + boxWidth > window.innerWidth - 100) {
        left = t.x - boxWidth - 20
    }

    // Prevent bottom overflow
    if (top + boxHeight > window.innerHeight - 50) {
        top = window.innerHeight - boxHeight - 50
    }

    return { left: left + 'px', top: top + 'px' }
}

// Initialize
onMounted(() => {
    loadPdf()
})

// Watch for page changes
watch(page, (newPage) => {
    jumpToPage.value = newPage
})
</script>
