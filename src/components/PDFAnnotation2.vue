<template>
  <div class="flex flex-col h-screen w-screen bg-gray-50">
    <!-- Top bar -->
    <div class="flex items-center justify-between px-4 py-3 bg-white border-b">
      <div class="flex items-center gap-3">
        <h1 class="text-lg font-semibold">PDF Annotations (Vue + @tato30/vue-pdf)</h1>
        <div class="text-sm text-gray-500">Page: {{ page }} / {{ numPages }}</div>
      </div>

      <div class="flex items-center gap-2">
        <button @click="prevPage" :disabled="page <= 1" class="px-3 py-1 bg-white border rounded disabled:opacity-50">Prev</button>
        <button @click="nextPage" :disabled="page >= numPages" class="px-3 py-1 bg-white border rounded disabled:opacity-50">Next</button>
        <button @click="downloadPdf" class="px-3 py-1 bg-amber-600 text-white rounded">Download</button>
      </div>
    </div>

    <!-- Main content -->
    <div class="flex flex-1 overflow-hidden">
      <!-- PDF + overlay -->
      <div class="flex-1 relative overflow-auto" id="pdf-scroll" ref="pdfScroll">
        <div
          ref="pdfViewerWrapper"
          class="relative p-6"
        >
          <!-- The clickable/viewable area that contains the PDF and text layer -->
          <div
            id="pdf-text-area"
            ref="textArea"
            class="relative bg-white rounded shadow overflow-auto"
            @mouseup="onTextMouseUp"
          >
            <!-- VuePDF renders here -->
            <VuePDF
              :pdf="pdf"
              :page="page"
              :scale="1.0"
              class="w-full"
              fit-parent
              :text-layer="true"
              :annotation-layer="true"
              @loaded="onPageLoaded"
            />
            <!-- overlay highlights (absolutely positioned over the text layer) -->
            <div
              v-for="h in highlightsForPage"
              :key="h.id"
              class="absolute rounded-sm transition-all"
              :class="{
                'shadow-glow': hoveredHighlightId === h.id,
                'ring-2 ring-amber-300': activeThreadId === h.id
              }"
              :style="highlightStyle(h)"
              @mouseenter="hoveredHighlightId = h.id"
              @mouseleave="hoveredHighlightId = null"
              @click.stop="openThread(h.id)"
            >
              <!-- using background color for highlight -->
            </div>

            <!-- Floating thread box for active thread -->
            <div
              v-if="activeThread"
              class="absolute bg-white shadow-xl rounded p-3 w-80 border"
              :style="threadBoxStyle(activeThread)"
            >
              <div class="flex items-start justify-between gap-2">
                <div class="text-sm font-semibold">Comment</div>
                <div class="text-sm text-gray-400 cursor-pointer" @click="activeThreadId = null">✖</div>
              </div>

              <div class="mt-3 max-h-48 overflow-auto space-y-2">
                <div v-for="c in activeThread.comments" :key="c.id" class="p-2 bg-gray-100 rounded">
                  <div class="text-sm text-gray-800">{{ c.text }}</div>
                  <div class="text-xs text-gray-500 mt-1">{{ c.time }}</div>
                </div>
                <div v-if="activeThread.comments.length === 0" class="text-xs text-gray-500">No comments yet</div>
              </div>

              <div class="mt-3 flex gap-2">
                <input v-model="replyText" placeholder="Reply..." class="flex-1 border px-2 py-1 rounded" @keyup.enter="sendReply"/>
                <button @click="sendReply" class="px-3 py-1 bg-amber-600 text-white rounded">Send</button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Sidebar -->
      <aside class="w-80 border-l bg-white overflow-auto">
        <div class="p-4">
          <h2 class="font-semibold text-gray-800">Threads</h2>
          <p class="text-xs text-gray-500">Click a thread to focus its highlight</p>

          <div class="mt-4 space-y-3">
            <div
              v-for="t in threads"
              :key="t.id"
              class="p-3 rounded border cursor-pointer hover:bg-gray-50 transition"
              :class="{
                'bg-amber-50 border-amber-200': activeThreadId === t.id,
                'ring-1 ring-amber-100': hoveredHighlightId === t.id
              }"
              @mouseenter="hoveredHighlightId = t.id"
              @mouseleave="hoveredHighlightId = null"
              @click="focusThread(t)"
            >
              <div class="flex items-center justify-between">
                <div class="text-sm font-medium">Thread {{ t.idShort }}</div>
                <div class="text-xs text-gray-500">Page {{ t.page }}</div>
              </div>

              <div class="text-sm text-gray-700 mt-2">
                {{ t.comments[0]?.text ?? '— no comment —' }}
              </div>

              <div class="mt-3 flex gap-2">
                <button class="text-xs px-2 py-1 border rounded text-gray-600" @click.stop="resolveThread(t)">Resolve</button>
                <button class="text-xs px-2 py-1 border rounded text-gray-600" @click.stop="deleteThread(t)">Delete</button>
              </div>
            </div>

            <div v-if="threads.length === 0" class="text-sm text-gray-500">No threads yet — select text to add a comment</div>
          </div>
        </div>
      </aside>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from "vue";
import { VuePDF, usePDF } from "@tato30/vue-pdf";

/* --------- PDF source (example) ---------- */
const { pdf } = usePDF("https://raw.githubusercontent.com/mozilla/pdf.js/ba2edeae/web/compressed.tracemonkey-pldi-09.pdf");

/* ---------- reactive state -------------- */
const numPages = ref(0);
const page = ref(1);

const threads = ref([]); // each: { id, page, x, y, width, height, comments: [...], idShort }
const activeThreadId = ref(null);
const hoveredHighlightId = ref(null);
const replyText = ref("");

const pdfScroll = ref(null);
const textArea = ref(null);
const pdfViewerWrapper = ref(null);

/* ---------- computed helpers ------------ */
const highlightsForPage = computed(() => threads.value.filter(t => t.page === page.value));
const activeThread = computed(() => threads.value.find(t => t.id === activeThreadId.value) || null);

/* ---------- PDF loaded hook ------------- */
const onPageLoaded = (payload) => {
  // payload may contain pages count depending on library implementation
  if (payload?.numPages) numPages.value = payload.numPages;
  // fallback if not provided
  if (!numPages.value) numPages.value = Math.max(1, numPages.value || 10);
};

/* ----------- pagination ----------------- */
const prevPage = () => {
  if (page.value > 1) page.value -= 1;
};
const nextPage = () => {
  if (page.value < numPages.value) page.value += 1;
};

/* ---------- utility id ------------------ */
const makeId = () => `${Date.now().toString(36)}-${Math.floor(Math.random()*10000)}`;
const shortId = (id) => id.toString().slice(-5);

/* ----------- selection handling ---------- */
const onTextMouseUp = (e) => {
  // Use the built-in selection to detect user selection on the rendered text-layer
  const selection = window.getSelection();
  if (!selection || selection.toString().trim() === "") return;

  // ensure selection is inside our text area
  const area = textArea.value;
  if (!area) return;
  const range = selection.getRangeAt(0);
  if (!area.contains(range.startContainer) && !area.contains(range.endContainer)) {
    selection.removeAllRanges();
    return;
  }

  // get bounding rect of selection (page relative)
  const selRect = range.getBoundingClientRect();
  const areaRect = area.getBoundingClientRect();

  // convert to coordinates relative to the top-left of area
  const x = selRect.left - areaRect.left + pdfScroll.value.scrollLeft;
  const y = selRect.top - areaRect.top + pdfScroll.value.scrollTop;
  const width = Math.max(20, selRect.width); // minimal width if selection small
  const height = Math.max(18, selRect.height); // minimal height

  // create thread
  const id = makeId();
  const t = {
    id,
    idShort: shortId(id),
    page: page.value,
    x,
    y,
    width,
    height,
    comments: [
      {
        id: makeId(),
        text: selection.toString().trim(),
        time: new Date().toLocaleString()
      }
    ],
    resolved: false
  };

  threads.value.push(t);

  // open thread and clear selection
  activeThreadId.value = id;
  selection.removeAllRanges();

  // small delay to allow UI measurement then scroll to visible
  setTimeout(() => scrollToHighlight(t), 120);
};

/* ---------- highlight style ---------------- */
const highlightStyle = (h) => {
  const base = {
    top: `${h.y}px`,
    left: `${h.x}px`,
    width: `${h.width}px`,
    height: `${h.height}px`,
    background: hoveredHighlightId === h.id ? 'linear-gradient(90deg, rgba(255,245,157,0.45), rgba(255,235,59,0.35))' : 'rgba(255,235,59,0.25)'
  };
  return base;
};

/* ---------- thread box position ------------- */
const threadBoxStyle = (t) => {
  // default position to the right of highlight; if overflow, flip to left
  const boxW = 320;
  const boxH = 220;
  const wrapper = pdfViewerWrapper.value?.getBoundingClientRect?.() || { left: 0, top: 0 };
  let left = t.x + t.width + 12;
  let top = t.y;

  const windowW = window.innerWidth;
  if (left + boxW > windowW - 100) {
    left = Math.max(12, t.x - boxW - 12);
  }

  const windowH = window.innerHeight;
  if (top + boxH > windowH - 80) {
    top = Math.max(12, windowH - boxH - 80);
  }

  // adjust relative to the wrapper (the overlay is positioned inside pdf-scroll)
  return {
    left: `${left}px`,
    top: `${top}px`
  };
};

/* ---------- open a thread on click ---------- */
const openThread = (id) => {
  activeThreadId.value = id;
  const t = threads.value.find(x => x.id === id);
  if (t) scrollToHighlight(t);
};

/* ---------- scroll to a highlight ---------- */
const scrollToHighlight = (t) => {
  // bring the highlight into view inside pdf-scroll container
  const container = pdfScroll.value;
  if (!container) return;

  const targetTop = t.y - container.clientHeight / 3;
  const targetLeft = Math.max(0, t.x - container.clientWidth / 3);
  container.scrollTo({
    top: Math.max(0, targetTop),
    left: Math.max(0, targetLeft),
    behavior: "smooth"
  });
};

/* ---------- sidebar helpers ---------- */
const focusThread = (t) => {
  // set page and open thread
  page.value = t.page;
  activeThreadId.value = t.id;
  setTimeout(() => scrollToHighlight(t), 120);
};

/* ---------- reply & thread actions ---------- */
const sendReply = () => {
  if (!replyText.value || !activeThread.value) return;
  activeThread.value.comments.push({
    id: makeId(),
    text: replyText.value.trim(),
    time: new Date().toLocaleString()
  });
  replyText.value = "";
};

const resolveThread = (t) => {
  t.resolved = true;
  if (activeThreadId.value === t.id) activeThreadId.value = null;
};

const deleteThread = (t) => {
  threads.value = threads.value.filter(x => x.id !== t.id);
  if (activeThreadId.value === t.id) activeThreadId.value = null;
};

/* ---------- download PDF ---------- */
const downloadPdf = () => {
  // If using a remote PDF URL from usePDF, you can use that URL to download
  // In this example, use the same url that usePDF uses
  const url = "https://raw.githubusercontent.com/mozilla/pdf.js/ba2edeae/web/compressed.tracemonkey-pldi-09.pdf";
  const link = document.createElement("a");
  link.href = url;
  link.download = "document.pdf";
  link.click();
};

/* ---------- initialization ---------- */
onMounted(() => {
  pdfScroll.value = document.getElementById("pdf-scroll");
  // numPages fallback
  numPages.value = 10;
});
</script>

<style scoped>
/* small glow shadow class for hover */
.shadow-glow {
  box-shadow: 0 6px 18px rgba(250, 204, 21, 0.25);
}
/* highlight border radius */
.absolute.rounded-sm {
  border-radius: 3px;
}
</style>
