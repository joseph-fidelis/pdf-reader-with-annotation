<template>
    <div class="flex flex-col h-screen w-screen bg-white fixed inset-0 overflow-hidden">

        <!-- Top navigation -->
        <div class="flex justify-between items-center px-5 py-3 bg-white">
            <div class="flex items-center gap-2 ">
                <h2 class="text-black font-semibold text-2xl">Title of Document</h2>
            </div>

            <div class="flex items-center gap-2"></div>

            <div class="flex items-center gap-2">
                <div @click="downloadPdf" v-if="pdf" class="px-3 py-1 bg-amber-600 h-11 justify-items-center text-white rounded-lg cursor-pointer flex justify-center items-center">
                    Comments 
                </div>
                <div @click="downloadPdf" v-if="pdf" class="px-3 py-1 bg-amber-600 h-11 justify-items-center text-white rounded-lg cursor-pointer flex justify-center items-center">
                    Reject
                </div>
                <div class="px-3 py-1 bg-amber-600 h-11 justify-items-center text-white rounded-lg cursor-pointer flex justify-center items-center" v-if="pdf" >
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
                        pageNum === page ? 'border-blue-500' : 'border-transparent'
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

                <div class="flex-1 flex justify-center items-start bg-white rounded shadow p-5 overflow-auto ">
                    <VuePDF :pdf="pdf" :page="page" @loaded="onPageLoaded" class="w-full" fit-parent :scale="1.0" :text-layer="true" :annotation-layer="true" />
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
                    <div @click="showComments = !showComments"
                        class="px-2 py-1  rounded text-xs text-black">
                        {{ showComments ? '▶' : '◀' }}
                </div>
                </div>

                <div v-if="showComments" class="flex flex-col flex-1 p-4 text-white">

                    <div class="flex-1 overflow-y-auto space-y-3">
                        <div v-for="comment in comments" :key="comment.id"
                            class="bg-gray-100 text-black rounded p-3 border-l-4 border-amber-600 cursor-pointer" @click="goToPage(comment.page)">

                            <div class="flex justify-between text-xs mb-1">
                                <span class="font-bold text-gray-700">{{ comment.author }}</span>
                                <span class="text-gray-500">{{ comment.time }}</span>
                            </div>

                            <p class="text-sm text-gray-800 text-left wrap-break-word whitespace-normal">{{ comment.text
                                }}</p>
                        </div>
                    </div>

                    <div class="flex mt-3">
                        <textarea v-model="newComment" placeholder="Add a comment..." rows="2"
                            class="w-3/4 p-2 border border-black rounded-2xl text-black resize-none"></textarea>

                        <div @click="addComment" :disabled="!newComment.trim()"
                            class="ml-2 w-1/4 bg-gray-700 text-white rounded-4xl disabled:opacity-50 flex justify-center items-center cursor-pointer">
                            ▶
                    </div>
                    </div>
                </div>
            </div>

        </div>
    </div>
</template>


<script setup>
import { ref, computed, watch, onMounted } from 'vue'
import { VuePDF, usePDF } from '@tato30/vue-pdf'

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
        loading.value = true
        setTimeout(() => {
            numPages.value = 10 // Example page count
            loading.value = false
        }, 500)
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

const addComment = () => {
    if (!newComment.value.trim()) return

    comments.value.push({
        id: Date.now(),
        page: page.value,
        author: 'You',
        time: new Date().toLocaleTimeString(),
        text: newComment.value.trim()
    })

    newComment.value = ''
}

const downloadPdf = () => {
    if (!pdf.value) return

    // Implement PDF download logic
    const link = document.createElement('a')
    link.href = props.pdfSrc
    link.download = 'document.pdf'
    link.click()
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
