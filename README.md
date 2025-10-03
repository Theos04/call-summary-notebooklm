<div style="text-align: center; background-color: #f1f8ff; padding: 20px; border-radius: 10px;">
  <h1>🚀 SummaryAI : NotebookLM Automation Suite</h1>
  <a href="https://github.com/Theos04/notepilot">
    <img src="https://img.shields.io/badge/Star-NotePilot-blue?style=for-the-badge&logo=github" alt="Star on GitHub">
  </a>
</div>

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)  
[![Selenium](https://img.shields.io/badge/Selenium-Automation-success.svg)](https://www.selenium.dev/)  
[![MongoDB](https://img.shields.io/badge/Database-MongoDB-green.svg)](https://www.mongodb.com/)  
[![Google Sheets](https://img.shields.io/badge/Google-Sheets-34A853.svg)](https://developers.google.com/sheets/api)  
[![License](https://img.shields.io/badge/License-MIT-lightgrey.svg)](LICENSE)  
[![GitHub Issues](https://img.shields.io/github/issues/yourusername/notepilot)](../../issues)  
[![GitHub Stars](https://img.shields.io/github/stars/yourusername/notepilot?style=social)](../../stargazers)  

<div style="color: #2c3e50; padding: 10px;">
  <p><b>NotePilot</b> is a powerful automation toolkit that supercharges <a href="https://notebooklm.google/">NotebookLM</a> using <b>Selenium + JavaScript orchestration</b>. It extracts structured outputs like summaries, topics, transcriptions, editor notes, task lists, and mind maps, then seamlessly syncs them to <b>Google Sheets</b>, <b>MongoDB</b>, or your custom workflows.</p>
  <p style="font-style: italic; color: #7f8c8d;">🧠 <b>Autopilot for NotebookLM</b>: Upload sources, extract insights, and route them to your tools with ease.</p>
</div>

---

## ✨ Features  

<div style="background-color: #e8f4f8; padding: 15px; border-radius: 8px; border-left: 5px solid #3498db;">
  - ✅ <b>Automated Uploads</b>: Push audio, documents, or transcripts to NotebookLM  
  - ✅ <b>Insight Extraction</b>: Summaries, topics, timelines, FAQs, and task lists  
  - ✅ <b>Note Panel Automation</b>: Extract editor content and navigate back to lists  
  - ✅ <b>Structured Outputs</b>: Capture mind maps, tables, and more  
  - ✅ <b>Workspace Management</b>: Clean up generated notes with confirmation handling  
  - ✅ <b>Data Integration</b>: Sync outputs to Google Sheets, MongoDB, or custom pipelines  
  - ✅ <b>Robust Error Handling</b>: Retry and wait logic for stable UI interactions  
  - ✅ <b>Extensible Framework</b>: Integrate with WhatsApp bots, delivery agents, or forecasting tools  
</div>

---

## 📲 Termux Audio Push Integration  

<div style="background-color: #f9f9f9; padding: 15px; border-radius: 8px;">
  <p>NotePilot integrates with <b>Termux</b> to create a <b>live audio call pipeline</b>. Here's how it works:</p>
  <ul>
    <li>📞 <b>Phone A (Termux)</b>: Records audio calls and uploads chunks via SSH</li>
    <li>🖥 <b>NotePilot Server</b>: Processes audio through NotebookLM, extracting summaries, transcriptions, and tasks</li>
    <li>🤖 <b>Downstream Agents</b>: Use insights for:
      <ul>
        <li>Auto-replies on WhatsApp</li>
        <li>Task/reminder creation</li>
        <li>Delivery service triggers (e.g., Rapido)</li>
        <li>Updates to Google Sheets or MongoDB</li>
      </ul>
    </li>
  </ul>
</div>

**Example Termux Script**:  
```bash
termux-microphone-record -e wav -l 60 call_audio.wav
scp call_audio.wav user@server:/path/to/notepilot/input/
