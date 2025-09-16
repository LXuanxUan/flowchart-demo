<template>
  <div class="app">
    <div class="left">
      <h3>流程定义</h3>
      <textarea v-model="text" rows="20" cols="40"></textarea>
      <button @click="generateGraph">生成流程图</button>
    </div>
    <div class="right graph-container" ref="container"></div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from "vue";
import { Graph } from "@antv/x6";

const container = ref<HTMLDivElement | null>(null);
let graph: Graph | null = null;

// 示例初始文本
const text = ref(`1. 开始1
2. 输入数据33
3. 数据处理
数据清洗、数据校对
4. 数据展示
5. 结束

1->2->3
2->|连线|4->5
3->5`);

onMounted(() => {
  graph = new Graph({
    container: container.value!,
    grid: true,
    background: { color: "#f5f5f5" },
  });
  
  // 双击节点就地编辑（不弹窗）
  graph.on('node:dblclick', ({ node }: any) => {
    showInlineEditor(node)
  })

  generateGraph();
});

let activeEditor: HTMLTextAreaElement | null = null

function showInlineEditor(node: any) {
  if (!graph || !container.value) return
  // 若已有编辑器，先移除
  if (activeEditor && activeEditor.parentElement) {
    activeEditor.parentElement.removeChild(activeEditor)
    activeEditor = null
  }

  const labelText = (node.attr('label/text') as string) || ''
  const parts = labelText.split('\n')
  const title = (parts[0] || '').trim()
  const desc = (parts[1] || '').trim()
  const initial = desc ? `${title}\n${desc}` : title

  const ta = document.createElement('textarea')
  ta.value = initial
  ta.style.position = 'absolute'
  ta.style.zIndex = '10'
  ta.style.resize = 'none'
  ta.style.outline = 'none'
  ta.style.border = '1px solid #409eff'
  ta.style.borderRadius = '4px'
  ta.style.padding = '6px 8px'
  ta.style.fontSize = '14px'
  ta.style.lineHeight = '1.4'
  ta.style.boxShadow = '0 0 0 2px rgba(64,158,255,.2)'
  ta.style.background = '#fff'

  // 计算节点在容器内的绝对位置
  const bbox = node.getBBox()
  const containerRect = container.value.getBoundingClientRect()
  let left = bbox.x
  let top = bbox.y
  let width = bbox.width
  let height = bbox.height

  try {
    // 使用 x6 的坐标换算（如果可用）
    const pagePt = (graph as any).localToPage ? (graph as any).localToPage({ x: bbox.x, y: bbox.y }) : null
    if (pagePt) {
      left = pagePt.x - containerRect.left
      top = pagePt.y - containerRect.top
      // 同步缩放
      if ((graph as any).zoom) {
        const z = (graph as any).zoom()
        width = bbox.width * z
        height = bbox.height * z
      }
    }
  } catch (_) {}

  ta.style.left = `${left}px`
  ta.style.top = `${top}px`
  ta.style.width = `${Math.max(60, width)}px`
  ta.style.height = `${Math.max(40, height)}px`

  container.value.appendChild(ta)
  activeEditor = ta
  ta.focus()
  ta.select()

  const commit = () => {
    if (!activeEditor) return
    const input = activeEditor.value
    const lines = input.split('\n')
    const t = (lines[0] || '').trim()
    const d = (lines.slice(1).join(' ') || '').trim()
    node.attr('label/text', d ? `${t}\n${d}` : t)

    // 清理
    if (activeEditor.parentElement) activeEditor.parentElement.removeChild(activeEditor)
    activeEditor = null

    // 同步 DSL 文本
    syncTextFromGraph()
  }

  const cancel = () => {
    if (!activeEditor) return
    if (activeEditor.parentElement) activeEditor.parentElement.removeChild(activeEditor)
    activeEditor = null
  }

  ta.addEventListener('keydown', (e) => {
    if (e.key === 'Enter' && (e.ctrlKey || e.metaKey)) {
      // Ctrl/Cmd + Enter 提交
      e.preventDefault()
      commit()
    } else if (e.key === 'Escape') {
      e.preventDefault()
      cancel()
    }
  })

  ta.addEventListener('blur', () => {
    // 失焦即提交
    commit()
  })
}

// 将当前图转换为 DSL 文本并写回 textarea
function syncTextFromGraph() {
  if (!graph) return

  const nodes = graph.getNodes()
  // 依据 id 排序（优先数字）
  nodes.sort((a: any, b: any) => {
    const na = parseFloat(a.id)
    const nb = parseFloat(b.id)
    if (!Number.isNaN(na) && !Number.isNaN(nb)) return na - nb
    return String(a.id).localeCompare(String(b.id))
  })

  const nodeLines: string[] = []
  nodes.forEach((n: any) => {
    const id = String(n.id)
    const labelText = (n.attr('label/text') as string) || ''
    const parts = labelText.split('\n')
    const title = (parts[0] || '').trim()
    const desc = (parts[1] || '').trim()
    nodeLines.push(`${id}. ${title}`)
    if (desc) nodeLines.push(desc)
  })

  const edges = graph.getEdges()
  const edgeLines: string[] = []
  edges.forEach((e: any) => {
    const src = e.getSourceCellId ? e.getSourceCellId() : (e.getSource()?.cell)
    const tgt = e.getTargetCellId ? e.getTargetCellId() : (e.getTarget()?.cell)

    // 读取第一个 label 的文本
    let labelText = ''
    try {
      const labels = e.getLabels ? e.getLabels() : (e.labels || [])
      const first = labels && labels[0]
      labelText = first?.attrs?.text?.text || ''
    } catch (_) {}

    if (src && tgt) {
      edgeLines.push(labelText ? `${src}->|${labelText}|${tgt}` : `${src}->${tgt}`)
    }
  })

  const combined = edgeLines.length > 0
    ? [...nodeLines, '', ...edgeLines].join('\n')
    : nodeLines.join('\n')

  text.value = combined
}

// 解析文本
function parseText(input: string) {
  const lines = input.split("\n").map(l => l.trim()).filter(Boolean);

  const nodes: any[] = [];
  const edges: any[] = [];
  const nodeMap: Record<string, any> = {};
  let i = 0;

  // 先解析节点
  while (i < lines.length && /^\d+\./.test(lines[i])) {
    const [id, title] = lines[i].split(".");
    let desc = "";
    // 下一行不是编号也不是边，认为是描述
    if (
        lines[i + 1] &&
        !/^\d+\./.test(lines[i + 1]) &&
        !/->/.test(lines[i + 1])
    ) {
      desc = lines[i + 1];
      i++;
    }
    nodeMap[id.trim()] = { id: id.trim(), title: title.trim(), desc };
    i++;
  }

  // 再解析连线
  const normalizeId = (s: string) => {
    const m = s.match(/^\|(.*?)\|(.*)$/);
    return m ? m[2].trim() : s.trim();
  };

  for (; i < lines.length; i++) {
    const l = lines[i];
    if (l.includes("->")) {
      const parts = l.split("->").map(s => s.trim()).filter(Boolean);

      for (let j = 0; j < parts.length - 1; j++) {
        const rawSrc = parts[j];
        const rawTgt = parts[j + 1];

        const src = normalizeId(rawSrc);
        const tgt = normalizeId(rawTgt);

        let label = "";
        const m = rawTgt.match(/^\|(.*?)\|/);
        if (m) {
          label = m[1];   // 边的文字
        }

        edges.push({ source: src, target: tgt, label });
      }
    }
  }

  const nodeIds = new Set(Object.keys(nodeMap));
  const safeEdges = edges.filter(e => nodeIds.has(e.source) && nodeIds.has(e.target));

  return { nodes: Object.values(nodeMap), edges: safeEdges };
}

// 生成图
function generateGraph() {
  if (!graph) return;
  graph.clearCells();

  const { nodes, edges } = parseText(text.value);

  graph.addNodes(
      nodes.map((n, idx) => ({
        id: n.id,
        shape: "rect",
        x: 100 + (idx % 3) * 200,
        y: 80 + Math.floor(idx / 3) * 120,
        width: 140,
        height: n.desc ? 70 : 50,
        attrs: {
          label: {
            text: n.desc ? `${n.title}\n${n.desc}` : n.title,
            fontSize: 14,
            textWrap: { width: -10, height: -10 },
          },
          body: {
            fill: "#f0f0ff",
            stroke: "#666",
            rx: 8,
            ry: 8,
          },
        },
      }))
  );

  graph.addEdges(
      edges.map((e) => ({
        source: e.source,
        target: e.target,
        labels: e.label
            ? [{ attrs: { text: { text: e.label, fill: "#333" } } }]
            : [],
      }))
  );
}
</script>

<style>
.app {
  display: flex;
  height: 100vh;
}
.left {
  width: 350px;
  padding: 10px;
  border-right: 1px solid #ddd;
}
.right {
  flex: 1;
}
.graph-container {
  width: 100%;
  height: 100%;
}
</style>
