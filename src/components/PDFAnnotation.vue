<template>
    <div class="flex flex-col h-screen w-screen bg-white fixed inset-0 overflow-hidden">

        <!-- Top navigation -->
        <div class="flex justify-between items-center px-5 py-3 bg-white border-b">
            <h2 class="text-black font-semibold text-2xl">Title of Document</h2>

            <div class="flex items-center gap-3">
                <button v-if="pdf" class="px-4 py-2 bg-amber-600 text-white rounded-lg font-medium">Comments</button>
                <button v-if="pdf" class="px-4 py-2 bg-red-600 text-white rounded-lg font-medium">Reject</button>
                <button v-if="pdf" class="px-4 py-2 bg-green-600 text-white rounded-lg font-medium">Approve</button>
            </div>
        </div>

        <!-- Main content -->
        <div class="flex flex-1 overflow-hidden">

            <!-- Thumbnail sidebar -->
            <div
                :class="['flex flex-col bg-gray-50 border-r transition-all duration-300', showThumbnails ? 'w-40' : 'w-12']">
                <div class="p-3  font-bold text-lg text-black">Pages</div>
                <div v-if="showThumbnails" class="flex-1 overflow-y-auto p-3 space-y-3">
                    <div v-for="n in totalPages" :key="n" @click="goToPage(n)" :class="['relative cursor-pointer rounded-lg overflow-hidden border-2 transition-all',
                        page === n ? 'border-amber-600 shadow-lg' : 'border-transparent hover:border-gray-300']">
                        <VuePDF :pdf="pdf" :page="n" :scale="0.2" class="w-full" />
                        <div class="absolute top-1 left-1 bg-black/70 text-white text-xs px-2 py-1 rounded">{{ n }}
                        </div>
                    </div>
                </div>
            </div>

            <!-- Main PDF viewer -->
            <div class="flex-1 flex overflow-hidden relative">

                <div ref="pdfScrollContainer" class="flex-1 overflow-auto p-8 bg-gray-100 pointer-events-none">

                    <div class="flex justify-center pointer-events-auto" @mouseup="handleTextSelection">
                        <VuePDF ref="pdfContainer" :pdf="pdf" :page="page" @loaded="onPageLoaded" class="shadow-2xl"
                            fit-parent text-layer :highlight-text="highlightText"
                            :highlight-options="highlightOptions" />
                    </div>
                </div>

                <!-- Thread marker dot -->
                
               
                    <div v-for="t in threads.filter(t => t.page === page)" :key="'marker-' + t.id"
                        class="pointer-events-auto cursor-pointer" >
                        <div class="absolute w-12 h-12 bg-amber-500 border-4 border-white rounded-full shadow-2xl hover:scale-110 flex items-center justify-center
                            "@click.stop="toggleThread(t.id)" :style="getThreadBoxPosition(t)">
                            <div class="rounded-full animate-ping bg-amber-400 opacity-75"></div>
                            <span class=" text-white text-sm font-bold z-10">
                                {{ t.comments.length || '0' }}
                            </span>
                        </div>
                    </div>
                
                
                <!-- Floating comment thread box -->
                <div v-for="t in threads.filter(t => t.page === page)" :key="'thread-' + t.id">
                    <div v-if="activeThreadId === t.id"
                        class="absolute bg-white shadow-2xl rounded-xl p-4 w-80 border border-gray-200 z-50"
                        :style="getThreadBoxPosition(t)">
                        <div class="flex justify-between items-start mb-3">
                            <h3 class="font-bold text-black">Comment Thread</h3>
                            <button @click="activeThreadId = null" class="text-red-600 text-xl">&times;</button>
                        </div>

                        <div class="max-h-64 overflow-y-auto space-y-3 mb-4">
                            <div v-for="c in t.comments" :key="c.id" class="bg-gray-100 p-3 rounded-lg">
                                <p class="text-sm text-gray-800">{{ c.text }}</p>
                                <span class="text-xs text-gray-500">{{ c.time }}</span>
                            </div>
                        </div>

                        <div class="flex gap-2">
                            <input v-model="t.newReply" placeholder="Add a reply..."
                                class="flex-1 border rounded-l-lg px-3 py-2 text-sm text-black" />
                            <button @click="addReply(t)"
                                class="bg-amber-600 text-white px-4 rounded-r-lg font-medium">Send</button>
                        </div>
                    </div>
                </div>

                <!-- Pagination -->
                <div
                    class="absolute bottom-6 left-1/2 -translate-x-1/2 bg-white/90 backdrop-blur rounded-full shadow-xl px-4 py-1 flex items-center gap-6 z-50">
                    <button @click="page > 1 && goToPage(page - 1)" :disabled="page === 1" class="text-2xl select-none"
                        :class="page > 1 ? 'hover:text-amber-600 cursor-pointer' : 'opacity-40'">
                        &lt;
                    </button>
                    <span class="font-bold text-lg text-black">{{ page }} / {{ totalPages }}</span>
                    <button @click="page < totalPages && goToPage(page + 1)" :disabled="page === totalPages"
                        class="text-2xl select-none"
                        :class="page < totalPages ? 'hover:text-amber-600 cursor-pointer' : 'opacity-40'">
                        &gt;
                    </button>
                </div>
            </div>


            <!-- Comments sidebar -->
            <div
                :class="['flex flex-col border-l bg-gray-50 transition-all duration-300', showComments ? 'w-64' : 'w-12']">
                <div class="p-4 border-b font-bold text-lg flex justify-between items-center text-black">
                    Comments ({{ threads.length }})
                    <!-- <button @click="showComments = !showComments" class="text-sm">{{ showComments ? 'Hide' : 'Show' }}</button> -->
                </div>

                <div v-if="showComments" class="flex-1 overflow-y-auto p-4 space-y-4">
                    <div v-for="thread in threads" :key="thread.id" @click="jumpToThread(thread)"
                        class="bg-white rounded-lg shadow hover:shadow-lg cursor-pointer transition-shadow p-4 border-l-4 border-amber-500">
                        <div class="text-sm italic text-amber-800 mb-2">“{{ thread.annotationText }}”</div>
                        <div class="text-xs text-gray-600 mb-2">Page {{ thread.page }}</div>
                        <div v-if="thread.comments.length" class="text-sm text-gray-700">
                            {{ thread.comments[thread.comments.length - 1].text }}
                        </div>
                        <div v-else class="text-xs text-gray-400">No replies yet</div>
                    </div>

                    <div v-if="!threads.length" class="text-center text-gray-500 py-10">
                        Highlight text to add a comment
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref, computed, watch, onMounted, nextTick } from 'vue'
import { VuePDF, usePDF } from '@tato30/vue-pdf'
import '@tato30/vue-pdf/style.css'

const { pdf, pages: totalPages } = usePDF('https://raw.githubusercontent.com/mozilla/pdf.js/ba2edeae/web/compressed.tracemonkey-pldi-09.pdf')

// State
const page = ref(1)
const showThumbnails = ref(true)
const showComments = ref(true)
const threads = ref([])
const activeThreadId = ref(null)
const pdfContainer = ref(null)
const pdfScrollContainer = ref(null)  // <-- important for scroll offset
const highlightText = ref(null)
const highlightOptions = ref({
    completeWords: false,
    ignoreCase: true,
})
// Methods
const goToPage = (num) => {
    if (num >= 1 && num <= totalPages.value) {
        page.value = num
    }
}

const jumpToThread = (thread) => {
    goToPage(thread.page)
    nextTick(() => {
        activeThreadId.value = thread.id
        highlightText.value = thread.annotationText;
        // pdfScrollContainer.value?.scrollTo({ top: thread.y - 200, behavior: 'smooth' })
    })
}

const handleTextSelection = async () => {
    await nextTick()

    const selection = window.getSelection()
    if (!selection.rangeCount) return

    const range = selection.getRangeAt(0)
    const selectedText = selection.toString().trim()
    if (!selectedText) return

    const canvas = pdfContainer.value?.$el?.querySelector('canvas')
    if (!canvas) return

    const canvasRect = canvas.getBoundingClientRect()
    const selRect = range.getBoundingClientRect()

    const scrollTop = pdfScrollContainer.value?.scrollTop || 0
    const scrollLeft = pdfScrollContainer.value?.scrollLeft || 0

    const highlightRect = {
        x: selRect.left - canvasRect.left + scrollLeft,
        y: selRect.top - canvasRect.top + scrollTop,
        width: selRect.width,
        height: selRect.height
    }

    const centerX = highlightRect.x + highlightRect.width / 2
    const centerY = highlightRect.y + highlightRect.height / 2

    const newThread = {
        id: Date.now(),
        page: page.value,
        x: centerX,
        y: centerY,
        highlightRect,
        annotationText: selectedText,
        comments: [],
        newReply: ''
    }

    threads.value.push(newThread)
    activeThreadId.value = newThread.id
    highlightText.value = removeSpecialCharacters(selectedText);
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
        time: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })
    })
    thread.newReply = ''
}

const getThreadBoxPosition = (t) => {
  const boxWidth = 360   // a little extra for shadow/padding
  const boxHeight = 440
  const margin = 20

  // Get the scrollable container's current scroll position
  const scrollContainer = pdfScrollContainer.value
  if (!scrollContainer) {
    return { left: '50%', top: '50%' } // fallback
  }

  const scrollTop = scrollContainer.scrollTop
  const scrollLeft = scrollContainer.scrollLeft

  // Convert marker's canvas-relative coordinates (t.x, t.y)
  // into viewport-relative coordinates (what CSS "left/top" expects)
  const markerXInViewport = t.x - scrollLeft
  const markerYInViewport = t.y - scrollTop

  // Start trying to place the box to the bottom-right of the marker
  let left = markerXInViewport + margin
  let top  = markerYInViewport + margin

  // Check if it would overflow right → flip to left side
  if (left + boxWidth > window.innerWidth - margin) {
    left = markerXInViewport - boxWidth - margin
  }

  // Check if it would overflow bottom → flip to top side
  if (top + boxHeight > window.innerHeight - margin) {
    top = markerYInViewport - boxHeight - margin
  }

  // Final safety: never go outside the screen
  left = Math.max(margin, Math.min(left, window.innerWidth - boxWidth - margin))
  top  = Math.max(margin, Math.min(top,  window.innerHeight - boxHeight - margin))

  return {
    left: `${left}px`,
    top:  `${top}px`
  }
}

const onPageLoaded = () => {
    console.log('Page loaded:', page.value)
}
const removeSpecialCharacters = (str) => {
    if (!str || typeof str !== 'string') return str || ''
    
    // Remove all characters except:
    // - A-Z (uppercase)
    // - a-z (lowercase)
    // - 0-9 (digits)
    // - Spaces
    return str.replace(/[^A-Za-z0-9\s]/g, '')
}

onMounted(() => {

    // totalPages is reactive from usePDF
    watch(totalPages, (val) => console.log('Total pages:', val))
})


</script>