<!-- <script setup>
import { VuePDF, usePDF } from '@tato30/vue-pdf'
import '@tato30/vue-pdf/style.css'

const { pdf } = usePDF('https://raw.githubusercontent.com/mozilla/pdf.js/ba2edeae/web/compressed.tracemonkey-pldi-09.pdf')
</script> -->

<template>
    <div class="pdf-viewer">
        <!-- Top navigation -->
        <div class="top-nav">
            <!-- <div class="nav-left">
                <button @click="goToPage(page - 1)" :disabled="page <= 1">
                    ← Previous
                </button>
                <span class="page-info">
                    Page {{ page }} of {{ numPages }}
                </span>
                <button @click="goToPage(page + 1)" :disabled="page >= numPages">
                    Next →
                </button>
            </div> -->
            <div class="nav-left">
                    <h4>Title of Document </h4>
            </div>
            <div class="nav-center">
                <!-- <input type="number" v-model.number="jumpToPage" min="1" :max="numPages"
                    @keyup.enter="goToPage(jumpToPage)" class="page-input">
                <button @click="goToPage(jumpToPage)">Go</button> -->
                <!-- <span class="zoom-controls">
                    <button @click="zoomOut">-</button>
                    <span>{{ Math.round(zoom * 100) }}%</span>
                    <button @click="zoomIn">+</button>
                </span> -->
            </div>
            <div class="nav-right">
                <button @click="downloadPdf" v-if="pdf">
                    Comments
                </button>
                <button @click="downloadPdf" v-if="pdf">
                    Reject
                </button>
                <button @click="downloadPdf" v-if="pdf">
                    Approve
                </button>

            </div>
        </div>

        <!-- Main content -->
        <div class="main-content">
            <!-- Thumbnail sidebar -->
            <div class="thumbnail-sidebar" :class="{ 'collapsed': !showThumbnails }">
                <div class="sidebar-header">
                    <h3>Pages</h3>
                    <button @click="showThumbnails = !showThumbnails" class="toggle-btn">
                        {{ showThumbnails ? '◀' : '▶' }}
                    </button>
                </div>
                <div class="thumbnails" v-if="showThumbnails">
                    <div v-for="pageNum in pages" :key="`thumb-${pageNum}`" :class="{ 'active': pageNum === page }"
                        @click="goToPage(pageNum)" class="thumbnail-item">
                        <div class="thumbnail-number">{{ pageNum }}</div>
                        <VuePDF :pdf="pdf" :page="pageNum" :scale="0.2" class="thumbnail" />
                    </div>
                </div>
            </div>

            <!-- Main PDF viewer -->
            <div class="pdf-main">
                <div class="pdf-container">
                    <VuePDF :pdf="pdf" :page="page"  @loaded="onPageLoaded" class="main-pdf" fit-parent/>
                </div>
                <div class="pdf-controls">
                    <button @click="goToPage(page - 1)" :disabled="page <= 1">
                    ←
                </button>
                <span class="page-info">
                    {{ page }}/{{ numPages }}
                </span>
                <button @click="goToPage(page + 1)" :disabled="page >= numPages">
                    →
                </button>
                </div>
            </div>

            <!-- Comments sidebar -->
            <div class="comments-sidebar" :class="{ 'collapsed': !showComments }">
                <div class="sidebar-header">
                    <h3>Comments</h3>
                    <button @click="showComments = !showComments" class="toggle-btn">
                        {{ showComments ? '▶' : '◀' }}
                    </button>
                </div>
                <div class="comments-section" v-if="showComments">
                    
                    <div class="comments-list">
                        <div v-for="comment in pageComments" :key="comment.id" class="comment-item">
                            <div class="comment-header">
                                <span class="comment-author">{{ comment.author }}</span>
                                <span class="comment-time">{{ comment.time }}</span>
                            </div>
                            <p class="comment-text">{{ comment.text }}</p>
                        </div>
                    </div>
                    <div class="comment-input">
                        <textarea v-model="newComment" placeholder="Add a comment..." rows="3"></textarea>
                        <button @click="addComment" :disabled="!newComment.trim()">
                            ▶
                        </button>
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
        // You would load your PDF here based on pdfSrc
        // For example:
        // pdf.value = await loadPdfFromUrl(props.pdfSrc)

        // Mock loading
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

<style scoped>
:root {
    height: 100vh;
    width: 100vw;
    margin: 0;
    padding: 0;
    overflow: hidden;
}

body, html {
    height: 100%;
    width: 100%;
    margin: 0;
    padding: 0;
    overflow: hidden;
}

.pdf-viewer {
    display: flex;
    flex-direction: column;
    height: 100vh;
    width: 100vw;
    max-height: 100vh;
    max-width: 100vw;
    min-height: 100vh;
    min-width: 100vw;
    background: #f5f5f5;
    margin: 0;
    padding: 0;
    overflow: hidden;
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    box-sizing: border-box;
}

.top-nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 20px;
    background: rgb(10, 10, 10);
    border-bottom: 1px solid #e0e0e0;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.nav-left,
.nav-center,
.nav-right {
    display: flex;
    align-items: center;
    gap: 10px;
    /* background-color: #333; */
    color: #f0ebeb;
}

.page-info {
    margin: 0 10px;
    font-weight: 500;
    color: #333;
}

.page-input {
    width: 60px;
    padding: 5px;
    border: 1px solid #ddd;
    border-radius: 4px;
    text-align: center;
}

.zoom-controls {
    display: flex;
    align-items: center;
    gap: 5px;
    margin-left: 20px;
}

button {
    padding: 6px 12px;
    border: 1px solid #ddd;
    background: rgb(44, 44, 44);
    border-radius: 4px;
    cursor: pointer;
    transition: all 0.2s;
}

button:hover:not(:disabled) {
    background: #f0f0f0;
}

button:disabled {
    opacity: 0.5;
    cursor: not-allowed;
}

.main-content {
    display: flex;
    flex: 1;
    overflow: hidden;
}

.thumbnail-sidebar,
.comments-sidebar {
    width: 250px;
    background: rgb(15, 15, 15);
    border-right: 1px solid #e0e0e0;
    display: flex;
    flex-direction: column;
    transition: width 0.3s;
}

.comments-sidebar {
    border-right: none;
    border-left: 1px solid #e0e0e0;
}

.sidebar-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 15px;
    border-bottom: 1px solid #e0e0e0;
}

.sidebar-header h3 {
    margin: 0;
    font-size: 16px;
}

.toggle-btn {
    padding: 2px 8px;
    font-size: 12px;
}

.thumbnail-sidebar.collapsed,
.comments-sidebar.collapsed {
    width: 40px;
}

.thumbnails {
    flex: 1;
    overflow-y: auto;
    padding: 10px;
}

.thumbnail-item {
    position: relative;
    margin-bottom: 10px;
    cursor: pointer;
    border: 2px solid transparent;
    border-radius: 4px;
    overflow: hidden;
}

.thumbnail-item.active {
    border-color: #4a90e2;
}

.thumbnail-number {
    position: absolute;
    top: 5px;
    left: 5px;
    background: rgba(0, 0, 0, 0.7);
    color: white;
    padding: 2px 6px;
    border-radius: 3px;
    font-size: 12px;
}

.thumbnail {
    width: 100%;
    height: auto;
    display: block;
}

.pdf-main {
    flex: 1;
    display: flex;
    flex-direction: column;
    padding: 20px;
    overflow: auto;
}

.pdf-container {
    flex: 1;
    display: flex;
    justify-content: center;
    align-items: flex-start;
    background: white;
    border-radius: 4px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
    overflow: auto;
    padding: 20px;
}

.main-pdf {
    max-width: 100%;
    height: auto;
}

.pdf-controls {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 15px;
    margin-top: 15px;
    padding: 10px;
    background: white;
    border-radius: 4px;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.comments-section {
    flex: 1;
    display: flex;
    flex-direction: column;
    padding: 15px;
    
}

.comment-input {
    margin-bottom: 10px;
    display: flex;
    flex-direction: row;

    
}

.comment-input textarea {
    width: 70%;
    padding: 10px;
    border: 1px solid #ddd;
    border-radius: 4px;
    /* resize: vertical;
    margin-bottom: 10px; */
}

.comment-input button {
    width: 10%;
    margin-left: 8px;
    border: 1px solid #ddd;
    border-radius: 4px;
    /* resize: vertical;
    margin-bottom: 10px; */
}

.comments-list {
    flex: 1;
    overflow-y: auto;
}

.comment-item {
    padding: 10px;
    margin-bottom: 10px;
    background: #f9f9f9;
    border-radius: 4px;
    border-left: 3px solid #4a90e2;
}

.comment-header {
    display: flex;
    justify-content: space-between;
    margin-bottom: 5px;
    font-size: 12px;
}

.comment-author {
    font-weight: bold;
    color: #333;
}

.comment-time {
    color: #666;
}

.comment-text {
    padding-right: 8;
    font-size: 14px;
    line-height: 1.4;
    justify-self: left;
    color: #333;
}
</style>