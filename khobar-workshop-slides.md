---
title: Cursor IDE Workshop - Khobar 2025
info: |
  Introduction to coding using AI and Large Language Models through Cursor IDE
class: bg-[#0F0F0F] text-white
mdc: true
theme: default
layout: cover
background: '#0F0F0F'
transition: slide-left
---

<div class="flex flex-col items-center justify-center h-full">
  <h1 class="text-6xl font-bold tracking-tight text-white mb-8">Cursor IDE Workshop</h1>
  <h2 class="text-3xl text-[#6E6E6E] mb-4">Khobar, KSA</h2>
  <p class="text-xl text-white opacity-80 mb-6">Introduction to AI-Powered Development Using Cursor IDE</p>
  <p class="text-lg text-[#6E6E6E]">Presented by <span class="text-white font-semibold">Abdulhakeem Almidan</span></p>
</div>

---
layout: two-cols
layoutClass: gap-8
class: px-6
---

# Workshop Agenda

<div class="text-center mb-6">
  <h2 class="text-xl font-bold mb-4">Part 1: Foundation</h2>
</div>

<div v-click="1" class="grid grid-cols-1 gap-2">  
  <div class="bg-[#171717] border border-[#252525] rounded-lg p-4 hover:bg-[#1F1F1F] transition-colors mb-2">
    <div class="flex justify-between items-center">
      <span class="text-[#6E6E6E] text-xs">5:00pm</span>
      <span class="font-semibold text-sm">🎯 Welcome & Introduction</span>
      <span class="text-[#6E6E6E] text-xs">10 min</span>
    </div>
  </div>
  
  <div class="bg-[#171717] border border-[#252525] rounded-lg p-4 hover:bg-[#1F1F1F] transition-colors mb-2">
    <div class="flex justify-between items-center">
      <span class="text-[#6E6E6E] text-xs">5:10pm</span>
      <span class="font-semibold text-sm">🧠 AI Evolution in Coding</span>
      <span class="text-[#6E6E6E] text-xs">10 min</span>
    </div>
  </div>
  
  <div class="bg-[#171717] border border-[#252525] rounded-lg p-4 hover:bg-[#1F1F1F] transition-colors mb-2">
    <div class="flex justify-between items-center">
      <span class="text-[#6E6E6E] text-xs">5:20pm</span>
      <span class="font-semibold text-sm">🔧 Cursor IDE Features</span>
      <span class="text-[#6E6E6E] text-xs">15 min</span>
    </div>
  </div>
  
  <div class="bg-[#171717] border border-[#252525] rounded-lg p-4 hover:bg-[#1F1F1F] transition-colors mb-2">
    <div class="flex justify-between items-center">
      <span class="text-[#6E6E6E] text-xs">5:35pm</span>
      <span class="font-semibold text-sm">💻 Todo App Workshop</span>
      <span class="text-[#6E6E6E] text-xs">20 min</span>
    </div>
  </div>
</div>

::right::

<div class="text-center mb-6 mt-14">
  <h2 class="text-xl font-bold mb-4">Part 2: Hands-On</h2>
</div>

<div v-click="2" class="grid grid-cols-1 gap-2">
  <div class="bg-[#171717] border border-[#252525] rounded-lg p-4 hover:bg-[#1F1F1F] transition-colors mb-2">
    <div class="flex justify-between items-center">
      <span class="text-[#6E6E6E] text-xs">5:55pm</span>
      <span class="font-semibold text-sm">🤝 Q&A Session</span>
      <span class="text-[#6E6E6E] text-xs">5 min</span>
    </div>
  </div>
  
  <div class="bg-[#171717] border border-[#252525] rounded-lg p-4 hover:bg-[#1F1F1F] transition-colors">
    <div class="flex justify-between items-center">
      <span class="text-[#6E6E6E] text-xs">6:00pm</span>
      <span class="font-semibold text-sm">🎉 Workshop End</span>
      <span class="text-[#6E6E6E] text-xs"></span>
    </div>
  </div>
</div>

---
layout: section
class: text-center
background: '#171717'
transition: slide-up
---

# The Evolution of AI in Coding

<div class="text-4xl font-bold text-white mb-8">🧠</div>

From Stack Overflow to AI assistants in your editor

---
layout: center
class: px-8
---

# The Journey of Developer AI Assistance

<div class="grid grid-cols-3 gap-8 mt-8 items-center">
  <div 
    v-motion
    :initial="{ opacity: 0, x: -50 }"
    :enter="{ opacity: 1, x: 0, transition: { delay: 200 } }"
    class="bg-[#171717] border border-[#252525] rounded-lg p-6 text-center hover:scale-105 transition-transform duration-300"
  >
    <div class="text-4xl mb-4">📚</div>
    <h3 class="text-xl font-bold mb-3">Stack Overflow Era</h3>
    <p class="text-sm text-[#6E6E6E]">Copy & paste solutions from forums</p>
    <p class="text-xs text-[#6E6E6E] mt-2">~2008-2020</p>
  </div>
  
  <div 
    v-motion
    :initial="{ opacity: 0, y: -50 }"
    :enter="{ opacity: 1, y: 0, transition: { delay: 600 } }"
    class="bg-[#171717] border border-[#252525] rounded-lg p-6 text-center hover:scale-105 transition-transform duration-300"
  >
    <div class="text-4xl mb-4">💬</div>
    <h3 class="text-xl font-bold mb-3">ChatGPT Revolution</h3>
    <p class="text-sm text-[#6E6E6E]">Tab switching to AI chat for code help</p>
    <p class="text-xs text-[#6E6E6E] mt-2">2022-2023</p>
  </div>
  
  <div 
    v-motion
    :initial="{ opacity: 0, x: 50 }"
    :enter="{ opacity: 1, x: 0, transition: { delay: 1000 } }"
    class="bg-[#171717] border border-[#252525] rounded-lg p-6 text-center hover:scale-105 transition-transform duration-300"
  >
    <div class="text-4xl mb-4">🤖</div>
    <h3 class="text-xl font-bold mb-3">AI-Native IDEs</h3>
    <p class="text-sm text-[#6E6E6E]">AI assistant directly in your editor</p>
    <p class="text-xs text-[#6E6E6E] mt-2">2023+</p>
  </div>
</div>

<div v-click="1" class="mt-8 text-center">
  <p class="text-lg text-white">We've moved from <span class="text-[#FF6B6B]">interrupting our workflow</span> to <span class="text-[#4ECDC4]">AI enhancing our flow</span></p>
</div>

---
layout: center
class: px-8
---

# AI is Gaining Massive Popularity

## The Rise of AI in Software Development

<div class="flex justify-center mt-8">
  <img src="/assets/AI_stats_by_perplexity.png" alt="AI Statistics" class="max-w-4xl w-full h-auto" />
</div>

<div v-click="1" class="mt-6 text-center">
  <p class="text-lg text-white">The numbers don't lie - <span class="text-[#4ECDC4]">AI is transforming how we code</span></p>
</div>

---
layout: center
class: px-8
---

# Why This Evolution Matters

<div class="grid grid-cols-2 gap-8 mt-8">
  <div v-click="1" class="bg-[#171717] border border-[#252525] rounded-lg p-6">
    <div class="text-center mb-4">
      <span class="text-3xl">⚡</span>
    </div>
    <h3 class="text-xl font-bold text-white mb-3">Speed & Context</h3>
    <p class="text-[#6E6E6E]">AI understands your codebase, no more explaining context</p>
  </div>

  <div v-click="2" class="bg-[#171717] border border-[#252525] rounded-lg p-6">
    <div class="text-center mb-4">
      <span class="text-3xl">🎯</span>
    </div>
    <h3 class="text-xl font-bold text-white mb-3">Precision</h3>
    <p class="text-[#6E6E6E]">Suggestions fit your coding style and project structure</p>
  </div>
  
  <div v-click="3" class="bg-[#171717] border border-[#252525] rounded-lg p-6">
    <div class="text-center mb-4">
      <span class="text-3xl">🔄</span>
    </div>
    <h3 class="text-xl font-bold text-white mb-3">Workflow Integration</h3>
    <p class="text-[#6E6E6E]">No context switching, stay in your development flow</p>
  </div>

  <div v-click="4" class="bg-[#171717] border border-[#252525] rounded-lg p-6">
    <div class="text-center mb-4">
      <span class="text-3xl">📚</span>
    </div>
    <h3 class="text-xl font-bold text-white mb-3">Learning Accelerated</h3>
    <p class="text-[#6E6E6E]">Ask questions and get immediate answers ... as you code and without switching windows/context</p>
  </div>
</div>

---
layout: section
class: text-center
background: '#171717'
transition: slide-up
---

# Enter Cursor IDE

<div class="text-4xl font-bold text-white mb-8">🎯</div>

The AI-native code editor leading this revolution

---
layout: center
class: px-8
---

# Meet Cursor IDE

<div class="grid grid-cols-2 gap-8 mt-8">
  <div class="bg-[#171717] border border-[#252525] rounded-lg p-6">
    <h3 class="text-xl font-bold mb-4">📊 About</h3>
    <ul class="text-left text-sm text-[#6E6E6E] space-y-2">
      <li><strong>Developer:</strong> Anysphere Inc</li>
      <li><strong>Initial Release:</strong> 2023</li>
      <li><strong>Latest Version:</strong> Cursor 1.0 (June 2025)</li>
      <li><strong>Written in:</strong> TypeScript</li>
      <li><strong>License:</strong> Proprietary</li>
    </ul>
  </div>
  
  <div class="bg-[#171717] border border-[#252525] rounded-lg p-6">
    <h3 class="text-xl font-bold mb-4">🌍 Availability</h3>
    <ul class="text-left text-sm text-[#6E6E6E] space-y-2">
      <li>✅ Windows</li>
      <li>✅ macOS</li>
      <li>✅ Linux</li>
      <li><strong>Type:</strong> Integrated Development Environment</li>
      <li><strong>Website:</strong> <a href="https://cursor.com" class="text-blue-400">cursor.com</a></li>
    </ul>
  </div>
</div>

<div v-click="1" class="mt-8 text-center">
  <p class="text-lg text-white">From startup to stable release in just 2 years - the fastest-growing AI IDE</p>
</div>

---
layout: center
class: px-8
---

# What Makes Cursor Special?

<div class="grid grid-cols-2 gap-8 mt-8">
  <div class="bg-[#171717] border border-[#252525] rounded-lg p-6">
    <h3 class="text-2xl font-bold text-white mb-4">Built for AI</h3>
    <ul class="text-left text-[#6E6E6E] space-y-2">
      <li>AI-first architecture</li>
      <li>Context-aware suggestions</li>
      <li>Multiple AI models supported</li>
      <li>Seamless workflow integration</li>
    </ul>
  </div>
  <div class="bg-[#171717] border border-[#252525] rounded-lg p-6">
    <h3 class="text-2xl font-bold text-white mb-4">VS Code Foundation</h3>
    <ul class="text-left text-[#6E6E6E] space-y-2">
      <li>Fork of VS Code</li>
      <li>Familiar interface</li>
      <li>Extensions compatibility</li>
      <li>Zero learning curve</li>
      <li>All your favorite features</li>
    </ul>
  </div>
</div>

---
layout: section
class: text-center
background: '#171717'
transition: slide-up
---

# Core Cursor Features

<div class="text-4xl font-bold text-white mb-8">🔧</div>

[cursor.com/features](https://cursor.com/features)

---
layout: center
class: px-8
---

# 1. Tab - Powered Autocomplete

<div class="grid grid-cols-2 gap-6 mt-6">
  <div class="bg-[#171717] border border-[#252525] rounded-lg p-4">
    <h3 class="text-lg font-bold mb-3">⭐ Smart Tab Features</h3>
    <ul class="text-xs text-[#6E6E6E] space-y-1 list-disc list-inside">
      <li>Multi-line edits across files</li>
      <li>Smart rewrites (fixes mistakes)</li>
      <li>Tab, Tab, Tab navigation</li>
      <li>Proprietary models for predictions</li>
    </ul>
  </div>
  
  <div class="bg-[#171717] border border-[#252525] rounded-lg p-4">
    <h3 class="text-lg font-bold mb-3">⌨️ Ctrl+K Inline Edit</h3>
    <ul class="text-xs text-[#6E6E6E] space-y-1 list-disc list-inside">
      <li>Edit code with AI assistance</li>
      <li>Generate completely new code</li>
      <li>Terminal Ctrl+K for commands</li>
      <li>Natural language to code</li>
    </ul>
  </div>
</div>

<div v-click="1" class="mt-4 text-center">
  <div class="bg-[#0F0F0F] border border-[#252525] rounded-lg p-3 max-w-xl mx-auto">
    <p class="text-xs text-[#6E6E6E]">
      <span class="text-white font-bold">Powered by:</span> Proprietary models built from billions of datapoints
    </p>
  </div>
</div>

---
layout: center
class: px-8
---

# 2. Chat - Enhanced Context & References

<div class="bg-[#171717] border border-[#252525] rounded-lg p-8 max-w-4xl mx-auto">
  <h3 class="text-2xl font-bold mb-6 text-center">💬 Smart Chat Features</h3>
  
  <div class="grid grid-cols-2 gap-8">
    <div>
      <h4 class="text-lg font-bold mb-3">📚 Reference & Context</h4>
      <ul class="text-sm text-[#6E6E6E] space-y-2">
        <li><strong>@</strong> symbols to reference code</li>
        <li><strong>@Web</strong> for up-to-date information</li>
        <li><strong>@LibraryName</strong> for documentation</li>
        <li><strong>@Docs</strong> for custom documentation</li>
      </ul>
    </div>
    <div>
      <h4 class="text-lg font-bold mb-3">🎯 Powerful Features</h4>
      <ul class="text-sm text-[#6E6E6E] space-y-2">
        <li>Use images for visual context</li>
        <li>Quick questions on selected code</li>
        <li>Internet search integration</li>
      </ul>
    </div>
  </div>
</div>

---
layout: center
class: px-8
---

# 3. Agent Mode - End-to-End Task Completion

<div class="bg-[#171717] border border-[#252525] rounded-lg p-8 max-w-4xl mx-auto">
  <h3 class="text-2xl font-bold mb-6 text-center">🤖 Ctrl+I Agent Features</h3>
  
  <div class="grid grid-cols-2 gap-8">
    <div>
      <h4 class="text-lg font-bold mb-3">🚀 Core Capabilities</h4>
      <ul class="text-sm text-[#6E6E6E] space-y-2">
        <li>Completes tasks end-to-end</li>
        <li>Finds context using custom retrieval</li>
        <li>Runs terminal commands automatically</li>
        <li>Loops on errors and applies fixes</li>
      </ul>
    </div>
    <div>
      <h4 class="text-lg font-bold mb-3">⚡ Smart Features</h4>
      <ul class="text-sm text-[#6E6E6E] space-y-2">
        <li>Fast edits applied instantly</li>
        <li>Uses proprietary models</li>
        <li>Keeps programmers in the loop</li>
        <li>Reduces manual debugging</li>
      </ul>
    </div>
  </div>
</div>

---
layout: center
class: px-8
---

# 4. Cursor Rules - Project Guidelines

<div class="bg-[#171717] border border-[#252525] rounded-lg p-8 max-w-4xl mx-auto">
  <h3 class="text-2xl font-bold mb-6 text-center">📋 Custom AI Behavior</h3>
  
  <div class="grid grid-cols-2 gap-8">
    <div>
      <h4 class="text-lg font-bold mb-3">🎯 What Are Rules?</h4>
      <ul class="text-sm text-[#6E6E6E] space-y-2">
        <li>Project-specific instructions for AI</li>
        <li>Coding style preferences</li>
        <li>Framework conventions</li>
        <li>Team standards and practices</li>
      </ul>
    </div>
    <div>
      <h4 class="text-lg font-bold mb-3">✨ Benefits</h4>
      <ul class="text-sm text-[#6E6E6E] space-y-2">
        <li>Consistent code generation</li>
        <li>Follows your team's patterns</li>
        <li>Reduces manual corrections</li>
        <li>Scales team knowledge</li>
      </ul>
    </div>
  </div>
</div>

<div v-click="1" class="mt-6 text-center">
  <div class="bg-[#0F0F0F] border border-[#252525] rounded-lg p-4 max-w-2xl mx-auto">
    <p class="text-sm text-[#6E6E6E]">
      <span class="text-white font-bold">Example:</span> "Always use TypeScript", "Follow React functional components", "Use Tailwind for styling"
    </p>
  </div>
  <div class="mt-4">
    <p class="text-sm text-[#6E6E6E]">
      <span class="text-white font-bold">Community Rules:</span> Find ready-to-use rules at <a href="https://cursor.directory/" class="text-blue-400 underline">cursor.directory</a>
    </p>
    <p class="text-xs text-[#6E6E6E] mt-1">Sharing of TypeScript, React, Python, and more rules</p>
  </div>
</div>

---
layout: center
class: px-8
---

# 5. Codebase Indexing

<div class="bg-[#171717] border border-[#252525] rounded-lg p-8 max-w-4xl mx-auto">
  <h3 class="text-2xl font-bold mb-6 text-center">🗂️ Understanding Your Code</h3>
  
  <div class="grid grid-cols-2 gap-8">
    <div>
      <h4 class="text-lg font-bold mb-3">🧠 How It Works</h4>
      <ul class="text-sm text-[#6E6E6E] space-y-2">
        <li>Scans your entire project</li>
        <li>Creates semantic understanding</li>
        <li>Maps relationships between files</li>
        <li>Builds context for AI suggestions</li>
      </ul>
    </div>
    <div>
      <h4 class="text-lg font-bold mb-3">🎯 Results</h4>
      <ul class="text-sm text-[#6E6E6E] space-y-2">
        <li>More accurate suggestions</li>
        <li>Better cross-file awareness</li>
        <li>Smarter refactoring</li>
        <li>Contextual completions</li>
      </ul>
    </div>
  </div>
</div>

---
layout: center
class: px-8
---

# 6. Documentation Indexing

<div class="bg-[#171717] border border-[#252525] rounded-lg p-8 max-w-4xl mx-auto">
  <h3 class="text-2xl font-bold mb-6 text-center">📚 Web-Based Knowledge</h3>
  
  <div class="grid grid-cols-2 gap-8">
    <div>
      <h4 class="text-lg font-bold mb-3">🌐 What You Can Index</h4>
      <ul class="text-sm text-[#6E6E6E] space-y-2">
        <li>Framework documentation</li>
        <li>API references</li>
        <li>Company internal docs</li>
        <li>Best practices guides</li>
      </ul>
    </div>
    <div>
      <h4 class="text-lg font-bold mb-3">🚀 Power of Context</h4>
      <ul class="text-sm text-[#6E6E6E] space-y-2">
        <li>AI follows official patterns</li>
        <li>Up-to-date with latest practices</li>
        <li>Consistent with documentation</li>
        <li>Reduces learning curve</li>
      </ul>
    </div>
  </div>
</div>

<div v-click="1" class="mt-6 text-center">
  <p class="text-lg text-white">Give your AI access to the same docs you read</p>
</div>

---
layout: center
class: text-center px-8
---

# And So Much More!

<div class="grid grid-cols-3 gap-6 mt-8">
  <div v-click="1" class="bg-[#171717] border border-[#252525] rounded-lg p-4">
    <div class="text-3xl mb-3">🧠</div>
    <h3 class="text-lg font-bold mb-2">Memory Bank</h3>
    <p class="text-sm text-[#6E6E6E]">Persistent context across sessions</p>
  </div>
  
  <div v-click="2" class="bg-[#171717] border border-[#252525] rounded-lg p-4">
    <div class="text-3xl mb-3">🔄</div>
    <h3 class="text-lg font-bold mb-2">Background Agent</h3>
    <p class="text-sm text-[#6E6E6E]">Parallel task execution</p>
  </div>
  
  <div v-click="3" class="bg-[#171717] border border-[#252525] rounded-lg p-4">
    <div class="text-3xl mb-3">💾</div>
    <h3 class="text-lg font-bold mb-2">Checkpoints</h3>
    <p class="text-sm text-[#6E6E6E]">Restore previous states</p>
  </div>
  
  <div v-click="4" class="bg-[#171717] border border-[#252525] rounded-lg p-4">
    <div class="text-3xl mb-3">📝</div>
    <h3 class="text-lg font-bold mb-2">AI Commit Messages</h3>
    <p class="text-sm text-[#6E6E6E]">Intelligent git commits</p>
  </div>
  
  <div v-click="5" class="bg-[#171717] border border-[#252525] rounded-lg p-4">
    <div class="text-3xl mb-3">🔗</div>
    <h3 class="text-lg font-bold mb-2">Model Context Protocol</h3>
    <p class="text-sm text-[#6E6E6E]">External tool integration</p>
  </div>
  
  <div v-click="6" class="bg-[#171717] border border-[#252525] rounded-lg p-4">
    <div class="text-3xl mb-3">🏗️</div>
    <h3 class="text-lg font-bold mb-2">Multi-Root Workspaces</h3>
    <p class="text-sm text-[#6E6E6E]">Multiple repository support</p>
  </div>
</div>

<div v-click="7" class="mt-8 text-center">
  <p class="text-xl text-white">Cursor is constantly evolving with new AI-powered features!</p>
</div>

---
layout: center
class: text-center px-8
---

# Extensibility & Ecosystem

<div class="grid grid-cols-2 gap-6 mt-8">
  <div v-click="1" class="bg-[#171717] border border-[#252525] rounded-lg p-6">
    <div class="flex items-center justify-between mb-4">
      <h3 class="text-lg font-bold">🧠 Graphiti</h3>
      <span class="text-[#FFD700] font-bold">⭐ 16k</span>
    </div>
    <p class="text-sm text-[#6E6E6E]">Build Real-Time Knowledge Graphs for AI Agents</p>
    <p class="text-xs text-[#6E6E6E] mt-2">getzep/graphiti</p>
  </div>
  
  <div v-click="2" class="bg-[#171717] border border-[#252525] rounded-lg p-6">
    <div class="flex items-center justify-between mb-4">
      <h3 class="text-lg font-bold">📋 Task Master</h3>
      <span class="text-[#FFD700] font-bold">⭐ 20k</span>
    </div>
    <p class="text-sm text-[#6E6E6E]">AI-powered task management for Cursor</p>
    <p class="text-xs text-[#6E6E6E] mt-2">eyaltoledano/claude-task-master</p>
  </div>
  
  <div v-click="3" class="bg-[#171717] border border-[#252525] rounded-lg p-6">
    <div class="flex items-center justify-between mb-4">
      <h3 class="text-lg font-bold">📚 Awesome Rules</h3>
      <span class="text-[#FFD700] font-bold">⭐ 32k</span>
    </div>
    <p class="text-sm text-[#6E6E6E]">Collection of curated Cursor rules</p>
    <p class="text-xs text-[#6E6E6E] mt-2">PatrickJS/awesome-cursorrules</p>
  </div>
  
  <div v-click="4" class="bg-[#171717] border border-[#252525] rounded-lg p-6">
    <div class="flex items-center justify-between mb-4">
      <h3 class="text-lg font-bold">🎯 Stagewise</h3>
      <span class="text-[#FFD700] font-bold">⭐ 5.2k</span>
    </div>
    <p class="text-sm text-[#6E6E6E]">Edit frontend code by selection</p>
    <p class="text-xs text-[#6E6E6E] mt-2">stagewise-io/stagewise</p>
  </div>
</div>

<div v-click="5" class="mt-8 text-center">
  <p class="text-lg text-white">Cursor's ecosystem is growing with <span class="text-[#4ECDC4]">powerful integrations</span> and community tools!</p>
</div>

---
layout: section
class: text-center
background: '#171717'
transition: slide-up
---

# Hands-On Workshop

<div class="text-4xl font-bold text-white mb-8">💻</div>

Building a Todo App with AI

---
layout: center
class: px-8
---

# Workshop: Todo App with Cursor

<div class="grid grid-cols-2 gap-8 mt-8">
  <div class="bg-[#171717] border border-[#252525] rounded-lg p-6">
    <h3 class="text-xl font-bold mb-4">🎯 What We'll Build</h3>
    <ul class="text-sm text-[#6E6E6E] space-y-2 list-disc list-inside">
      <li>Simple, functional todo application</li>
      <li>Add, edit, delete tasks</li>
      <li>Mark tasks as complete</li>
      <li>Local storage persistence</li>
      <li>Clean, responsive UI</li>
    </ul>
  </div>
  
  <div class="bg-[#171717] border border-[#252525] rounded-lg p-6">
    <h3 class="text-xl font-bold mb-4">🤖 How AI Will Help</h3>
    <ul class="text-sm text-[#6E6E6E] space-y-2 list-disc list-inside">
      <li>Generate HTML structure</li>
      <li>Create CSS styling</li>
      <li>Write JavaScript functionality</li>
      <li>Handle edge cases</li>
      <li>Add accessibility features</li>
    </ul>
  </div>
</div>

<div v-click="1" class="mt-8 text-center">
  <div class="bg-[#0F0F0F] border border-[#252525] rounded-lg p-4 max-w-2xl mx-auto">
    <p class="text-lg text-white">🚀 Goal: Write minimal guidelines, and let the editor do the heavy lifting!</p>
  </div>
</div>

---
layout: center
class: px-8 text-center
---

# Q&A Session

---
layout: center
class: px-8 text-center
---

# Next Steps & Resources

<div class="mt-8 flex justify-center gap-8">
<div class="grid grid-cols-2 gap-8">
  <div class="bg-[#171717] border border-[#252525] rounded-lg p-6">
    <h3 class="text-lg font-bold mb-4 text-white">🚀 Start Your Journey</h3>
    <p class="text-sm text-[#6E6E6E]">Download Cursor and begin your AI-powered development</p>
  </div>
  <div class="bg-[#171717] border border-[#252525] rounded-lg p-6">
    <h3 class="text-lg font-bold mb-4 text-white">📚 Learn More</h3>
    <p class="text-sm text-[#6E6E6E]">cursor.com/features & docs.cursor.com</p>
  </div>
  <div class="bg-[#171717] border border-[#252525] rounded-lg p-6">
    <h3 class="text-lg font-bold mb-4 text-white">👥 Join Community</h3>
    <p class="text-sm text-[#6E6E6E] mb-4">Connect with other AI-powered developers</p>
    <div class="flex justify-center">
      <div class="w-20 h-20 bg-white rounded-lg flex items-center justify-center">
        <img src="/assets/discord_qr_code.jpg" alt="Discord QR Code" class="w-full h-full object-cover rounded-lg" />
      </div>
    </div>
  </div>
  <div class="bg-[#171717] border border-[#252525] rounded-lg p-6">
    <h3 class="text-lg font-bold mb-4 text-white">🔄 Practice</h3>
    <p class="text-sm text-[#6E6E6E]">Build more projects to master AI-assisted development</p>
  </div>
</div>
</div>

---
layout: center
class: text-center px-8
---

# Thank You! 🙏

<div class="mt-8">
  <h2 class="text-2xl font-bold mb-4">Welcome to the Future of Development</h2>
  <p class="text-lg text-[#6E6E6E] mb-4">The AI revolution in coding has just begun</p>
  
  <div class="bg-[#171717] border border-[#252525] rounded-lg p-6 max-w-md mx-auto">
    <h3 class="text-xl font-bold mb-4">Presented by</h3>
    <p class="text-xl text-white font-semibold mb-3">Abdulhakeem Almidan</p>
    <p class="text-sm text-[#6E6E6E] mb-2">📧 hakeemmidan@gmail.com</p>
  </div>
</div>

<div class="flex justify-center gap-8 items-center">
  <div class="text-center">
    <div class="w-32 h-32 bg-white rounded-lg flex items-center justify-center">
      <img src="/assets/cursor_downloads_qr.png" alt="Download Cursor QR" class="w-full h-full object-cover rounded-lg" />
    </div>
    <p class="text-white mt-2">Download Cursor IDE</p>
  </div>
  
  <div class="text-center">
    <div class="w-32 h-32 bg-white rounded-lg flex items-center justify-center">
      <img src="/assets/abdulhakeem_linkedin_qr.png" alt="LinkedIn QR" class="w-full h-full object-cover rounded-lg" />
    </div>
    <p class="text-white mt-2">Stay Connected</p>
  </div>
</div>

<!-- Brought to you by Cursor circular stamp -->
<div class="absolute bottom-8 right-8">
  <img src="/assets/brought_to_you_by_cursor.png" alt="Brought to you by Cursor" class="w-48 h-40 rounded-full hover:scale-105 transition-transform duration-300" />
</div>