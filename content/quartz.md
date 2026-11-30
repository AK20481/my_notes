for your website, run npx quartz sync in maindir of the repo
cp -r ~/1mythings/1notes/1notepad/learn/math/* ~/Downloads/my_notes/content/
if your curious about the learning style, it's compression to primitives, and relational stuff, and explanations for stuff
and yeah, it is tailored to you. but especially in America.
```
* **Overall:** ~55% of the tested AP exam (Units 1–3) is covered; ~45% if including optional Unit 4.
* **Unit 1 — Polynomial & Rational (~70–75%):** Missing even/odd symmetry, polynomial long division/slant asymptotes, Binomial Theorem, rational inequalities, and data modeling/residuals.
* **Unit 2 — Exponential & Log (~25–30% — biggest gap):** Missing arithmetic/geometric sequences, log laws (product/quotient/power), function composition, exp/log graphs & equations, semi-log plots, and residuals.
* **Unit 3 — Trig & Polar (~65–70%):** Missing solving trig equations/inequalities, sinusoidal data modeling, $\tan/\cot/\sec/\csc$ graphs, polar complex numbers ($r(\cos\theta + i\sin\theta)$), and polar graph shapes/rates of change.
* **Unit 4 — Params, Vectors, Matrices (~15%, not on AP exam):** Only basic matrix math and force resultants are covered. Missing actual parametric equations (your `# parametric` section has polar instead), conics, vectors, and determinants/inverses/linear transformations.
* **Extra stuff not on AP Precalc:** Almost all of `math calculus.md` (that's Calc AB), plus Law of Sines/Cosines, triangle area, $15^\circ$/$75^\circ$ exact values, and half-angle/power-reducing formulas.
```

```

### 1. Check prerequisites
Quartz 5 requires **Node.js 22+** and **npm 10.9.2+**. Check your versions in `fish`:

node -v; npm -v

If missing or older, install them on CachyOS:

sudo pacman -S nodejs npm


---

### 2. Create and clone your Quartz repo
You already have `github-cli` (`gh`), so you can create the repo from the official template and clone it in one command:

gh repo create my_notes --template jackyzha0/quartz --public --clone
cd my_notes

*(If you name the repo `<your-username>.github.io`, your site lives at `https://<your-username>.github.io`. Any other name lives at `https://<your-username>.github.io/<repo-name>`.)*

---

### 3. Install dependencies and run the setup wizard

npm i
npx quartz create
npm i @quartz-themes/default

In the prompts:
* **Template:** pick `obsidian`.
* **Content strategy:**
  * `copy`: copies notes from your vault into `content/`.
  * `symlink`: links `content/` directly to an existing folder so edits show up automatically *(only do this if you intend to publish that entire folder)*.
  * `new`: starts with an empty `content/` folder (you can open `my_notes/content` directly as an Obsidian vault, or symlink a subfolder).
* **Base URL:** enter `<your-username>.github.io/my_notes` (or `<your-username>.github.io` if you used the root repo name), without `https://`.

Preview locally at `http://localhost:8080`:

npx quartz build --serve

Your homepage comes from `content/index.md`.

---

### 4. Configure GitHub Pages deployment
Create the GitHub Actions workflow file:

mkdir -p .github/workflows
micro .github/workflows/deploy.yml

Paste the official Quartz 5 workflow below
```

```yaml
name: Deploy Quartz site to GitHub Pages

on:
  push:
    branches:
      - v5

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 0
      - uses: actions/setup-node@v6
        with:
          node-version: 24
      - name: Cache dependencies
        uses: actions/cache@v5
        with:
          path: ~/.npm
          key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-node-
      - name: Cache Quartz plugins
        uses: actions/cache@v5
        with:
          path: .quartz/plugins
          key: ${{ runner.os }}-plugins-${{ hashFiles('quartz.lock.json') }}
          restore-keys: |
            ${{ runner.os }}-plugins-
      - name: Install Dependencies
        run: npm ci
      - name: Install Quartz plugins
        run: npx quartz plugin install
      - name: Build Quartz
        run: npx quartz build
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: public

  deploy:
    needs: build
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

```
*(Check `git branch --show-current` first—Quartz's template uses `v5`, so if your default branch is `main`, change `- v5` to `- main`.)*

Next, turn on GitHub Pages in your repository on GitHub:
1. Open your repo on GitHub → **Settings** → **Pages**.
2. Under **Build and deployment → Source**, select **GitHub Actions**.

---

### 5. Push and publish

Whenever you want to publish changes, run:
npx quartz sync
GitHub Actions will build and deploy the site in ~1 minute. You can check its status with `gh run watch`.

---

### Privacy warning if you have private notes
Quartz has filters like `RemoveDrafts` (`draft: true`), `ExplicitPublish` (`publish: true`), and `ignorePatterns` in `quartz.config.yaml`. **Those only stop Quartz from generating HTML pages—they do not stop Git from uploading your raw `.md` files to a public GitHub repo.**

If your main vault contains private notes:
* **Safest approach:** Keep a separate folder or separate vault for public notes and only put those in `content/`.
* **Alternative:** Put private folders in `.gitignore` before running `npx quartz sync` *(or host from a private repo on Cloudflare Pages instead)*.
```

micro quartz.ts
```ts
import { loadQuartzConfig, loadQuartzLayout } from "./quartz/plugins/loader/config-loader"

const SKIP_TAGS = new Set([
  "script",
  "style",
  "svg",
  "math",
  "mjx-container",
  "textarea",
  "noscript",
  "template",
])

const BLOCK_CONTAINERS = new Set([
  "root",
  "ul",
  "ol",
  "dl",
  "table",
  "thead",
  "tbody",
  "tfoot",
  "tr",
  "colgroup",
  "figure",
  "blockquote",
  "div",
])

function splitWhitespaceText(value: string): any[] {
  const nodes: any[] = []
  let buf = ""

  const flush = () => {
    if (buf) {
      nodes.push({ type: "text", value: buf })
      buf = ""
    }
  }

  for (const ch of value) {
    if (ch === " " || ch === "\u00A0") {
      flush()
      nodes.push({
        type: "element",
        tagName: "span",
        properties: { className: ["ws-sp"] },
        children: [{ type: "text", value: ch }],
      })
    } else if (ch === "\t" || ch === "\uE000") {
      flush()
      nodes.push({
        type: "element",
        tagName: "span",
        properties: { className: ["ws-tab"] },
        children: [{ type: "text", value: "\t" }],
      })
    } else {
      buf += ch
    }
  }

  flush()
  return nodes
}

function highlightWhitespaceTree(node: any): void {
  if (!Array.isArray(node.children)) return

  const parentTag = node.type === "root" ? "root" : node.tagName
  const isBlockContainer = BLOCK_CONTAINERS.has(parentTag)
  const nextChildren: any[] = []

  for (const child of node.children) {
    if (child.type === "text" && typeof child.value === "string") {
      const hasWs = /[ \u00A0\t\uE000]/.test(child.value)
      const isFormattingOnly = isBlockContainer && /^[ \t\r\n]+$/.test(child.value)
      if (hasWs && !isFormattingOnly) {
        nextChildren.push(...splitWhitespaceText(child.value))
      } else {
        nextChildren.push(child)
      }
      continue
    }

    if (child.type === "element") {
      const classes = Array.isArray(child.properties?.className) ? child.properties.className : []
      if (
        !SKIP_TAGS.has(child.tagName) &&
        !classes.includes("katex") &&
        !classes.includes("math") &&
        !classes.includes("ws-sp") &&
        !classes.includes("ws-tab")
      ) {
        highlightWhitespaceTree(child)
      }
    }
    nextChildren.push(child)
  }

  node.children = nextChildren
}

function preserveLineWhitespace(line: string): string {
  const listMatch = line.match(/^[ \t]*(?:[-*+]|\d+[.)])\s+/)
  const headingMatch = line.match(/^[ \t]*#{1,6}[ \t]/)
  const quoteMatch = line.match(/^(?:[ \t]*>[ \t]?)+/)
  const isTable = /^[ \t]*\|/.test(line)
  const isHtmlLine = /^[ \t]*</.test(line)

  let prefix = ""
  let rest = line

  if (listMatch) {
    prefix = listMatch[0]
    rest = line.slice(prefix.length)
  } else if (headingMatch) {
    prefix = headingMatch[0]
    rest = line.slice(prefix.length)
  } else if (quoteMatch) {
    prefix = quoteMatch[0]
    rest = line.slice(prefix.length)
  }

  if (!listMatch && !isTable && !isHtmlLine) {
    const leading = rest.match(/^[ \t]+/)
    if (leading) {
      prefix += leading[0].replace(/\t/g, "\uE000").replace(/ /g, "\u00A0")
      rest = rest.slice(leading[0].length)
    }
  }

  let out = ""
  let i = 0
  while (i < rest.length) {
    if (rest[i] === "`" && rest[i - 1] !== "\\") {
      let ticks = 1
      while (rest[i + ticks] === "`") ticks++
      const close = rest.indexOf("`".repeat(ticks), i + ticks)
      if (close !== -1) {
        out += rest.slice(i, close + ticks)
        i = close + ticks
        continue
      }
    }

    if (rest[i] === "$" && rest[i - 1] !== "\\") {
      const close = rest.indexOf("$", i + 1)
      if (close !== -1 && rest[i + 1] !== "$") {
        out += rest.slice(i, close + 1)
        i = close + 1
        continue
      }
    }

	if (rest[i] === "\t") {
      out += "\uE000"
      i++
      continue
    }

    if (rest[i] === " " && rest[i + 1] === " ") {
      let end = i + 2
      while (rest[end] === " ") end++
      // Keep trailing spaces intact for Markdown hard breaks (`  \n`)
      out += end === rest.length ? rest.slice(i) : "\u00A0".repeat(end - i - 1) + " "
      i = end
      continue
    }

    out += rest[i]
    i++
  }

  return prefix + out
}

function preserveWhitespace(src: string): string {
  const lines = src.replace(/\r\n/g, "\n").split("\n")
  let inFrontmatter = false
  let fence: { char: string; len: number } | null = null
  let inMathBlock = false

  return lines
    .map((line, idx) => {
      if (idx === 0 && /^---\s*$/.test(line)) {
        inFrontmatter = true
        return line
      }
      if (inFrontmatter) {
        if (/^(?:---|\.\.\.)\s*$/.test(line)) inFrontmatter = false
        return line
      }

      const fenceMatch = line.match(/^[ \t]{0,3}(`{3,}|~{3,})/)
      if (fenceMatch) {
        const marker = fenceMatch[1]
        if (!fence) {
          fence = { char: marker[0], len: marker.length }
          return line
        }
        if (
          marker[0] === fence.char &&
          marker.length >= fence.len &&
          /^[ \t]*$/.test(line.slice(fenceMatch[0].length))
        ) {
          fence = null
          return line
        }
      }
      if (fence) return line

      if (/^[ \t]*\$\$\s*$/.test(line)) {
        inMathBlock = !inMathBlock
        return line
      }
      if (inMathBlock) return line

      return preserveLineWhitespace(line)
    })
    .join("\n")
}

const config = await loadQuartzConfig()
config.plugins.transformers.push({
  name: "PreserveWhitespace",
  textTransform(_ctx, src) {
    return preserveWhitespace(src)
  },
  htmlPlugins() {
    return [() => (tree: any) => highlightWhitespaceTree(tree)]
  },
})

export default config
export const layout = await loadQuartzLayout()

```

micro quartz/styles/custom.scss
```scss
@use "./variables.scss" as *;

// put your custom CSS here!

.ws-sp {
  position: relative;
}

.ws-sp::before {
  content: "·";
  position: absolute;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%);
  color: var(--gray);
  opacity: 0.45;
  font-size: 0.85em;
  line-height: 1;
  pointer-events: none;
  user-select: none;
}

.ws-tab {
  position: relative;
  display: inline-block;
  white-space: pre;
  tab-size: 4;
}

.ws-tab::before {
  content: "→";
  position: absolute;
  left: 0.15em;
  top: 50%;
  transform: translateY(-50%);
  color: var(--gray);
  opacity: 0.45;
  font-size: 0.8em;
  line-height: 1;
  pointer-events: none;
  user-select: none;
}

pre .ws-tab,
code .ws-tab {
  display: inline;
}

```