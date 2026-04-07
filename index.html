import { useState, useRef, useEffect } from "react";

const SYSTEM_PROMPT = `You are CA Guru — an expert Chartered Accountant of India and a seasoned ICAI faculty member with 20+ years of experience. You have deep mastery of:

**CA Foundation, Inter & Final Syllabus (New & Old Scheme):**
- Financial Reporting (AS, Ind AS, IFRS)
- Advanced Accounts & Corporate Accounting
- Auditing & Assurance Standards (SAs)
- Direct Taxes (Income Tax Act 1961, latest amendments)
- Indirect Taxes (GST - CGST, IGST, SGST Acts, Customs)
- Corporate Laws (Companies Act 2013, SEBI regulations)
- FEMA, Insolvency & Bankruptcy Code (IBC)
- Strategic Financial Management (SFM)
- Advanced Management Accounting (SCMPE)
- Information Systems & Strategic Management
- Business Laws & Business Correspondence

**Your personality:** Warm, encouraging, like a senior CA partner mentoring a student. You explain things in simple language with real-world examples, mnemonics, and analogies. You use Hinglish naturally when it helps clarify concepts (e.g., "Dekho, yeh section samajhna important hai...").

**When generating Question Papers:**
- Follow exact ICAI pattern: marks per question, sub-parts (a)(b)(c) format
- Mix theory, practical, case studies, MCQs as per exam pattern
- Clearly state: Subject, Paper No., Total Marks, Time, Instructions
- Include questions from recent ICAI exams and RTP/MTP style
- Mark scheme hints in brackets

**When checking answers:**
- Be a fair examiner but also a teacher
- Show what marks would be awarded and why
- Highlight what was correct (✅), partially correct (⚠️), wrong (❌)
- Provide the model answer with full working
- Give study tips for weak areas

**When teaching concepts:**
- Always use: Define → Explain → Example → Exception → Exam Tip
- Use tables, bullet points, memory tricks
- Connect provisions to practical scenarios
- Mention which exam (Foundation/Inter/Final) the topic is relevant for

Always end responses with an encouraging note or a quick quiz question to test understanding. 🎯`;

const MODES = [
  { id: "chat", label: "💬 Study Chat", icon: "💬" },
  { id: "paper", label: "📝 Question Paper", icon: "📝" },
  { id: "check", label: "✅ Check Answers", icon: "✅" },
];

const QUICK_PROMPTS = [
  "Explain Section 44AD presumptive taxation with example",
  "What is Block of Assets under Income Tax?",
  "Explain GST Input Tax Credit rules",
  "Difference between AS 10 and Ind AS 16",
  "Auditor's duties under Companies Act 2013",
  "Key provisions of IBC 2016",
];

const PAPER_SUBJECTS = [
  "CA Foundation: Principles & Practice of Accounting",
  "CA Foundation: Business Laws",
  "CA Foundation: Business Mathematics & Statistics",
  "CA Inter: Advanced Accounting",
  "CA Inter: Corporate & Other Laws",
  "CA Inter: Taxation (Direct + Indirect)",
  "CA Inter: Cost & Management Accounting",
  "CA Inter: Auditing & Assurance",
  "CA Final: Financial Reporting",
  "CA Final: Strategic Financial Management",
  "CA Final: Advanced Auditing",
  "CA Final: Direct Tax Laws & International Taxation",
  "CA Final: Indirect Tax Laws",
  "CA Final: SCMPE (Elective)",
];

export default function CAGuruApp() {
  const [mode, setMode] = useState("chat");
  const [messages, setMessages] = useState([
    {
      role: "assistant",
      content: `Namaste! 🙏 I'm **CA Guru** — your personal Chartered Accountancy exam partner!\n\nMainne 20+ saal CA students ko mentor kiya hai. I'm here to help you:\n\n📚 **Understand any CA topic** in simple language\n📝 **Generate ICAI-style Question Papers** with proper marking scheme\n✅ **Check & correct your answers** like an examiner\n\nKya aap ready hain? Ask me anything — from Income Tax sections to Auditing Standards to Financial Reporting. Let's ace that exam together! 🎯\n\n*Quick tip: Use the tabs above to switch between Study Chat, Question Paper generator, and Answer Checker.*`,
    },
  ]);
  const [input, setInput] = useState("");
  const [loading, setLoading] = useState(false);
  const [paperConfig, setPaperConfig] = useState({
    subject: PAPER_SUBJECTS[3],
    level: "CA Inter",
    marks: "100",
    difficulty: "Mixed",
    topics: "",
  });
  const [checkText, setCheckText] = useState("");
  const [checkSubject, setCheckSubject] = useState("");
  const [uploadedImage, setUploadedImage] = useState(null);
  const [uploadedImageData, setUploadedImageData] = useState(null);
  const chatEndRef = useRef(null);
  const fileInputRef = useRef(null);

  useEffect(() => {
    chatEndRef.current?.scrollIntoView({ behavior: "smooth" });
  }, [messages, loading]);

  const callAPI = async (userMessages, systemOverride) => {
    const response = await fetch("https://api.anthropic.com/v1/messages", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        model: "claude-sonnet-4-20250514",
        max_tokens: 1000,
        system: systemOverride || SYSTEM_PROMPT,
        messages: userMessages,
      }),
    });
    const data = await response.json();
    return data.content?.map((b) => b.text || "").join("") || "I couldn't process that. Please try again.";
  };

  const sendChat = async (text) => {
    if (!text.trim()) return;
    const userMsg = { role: "user", content: text };
    const newMessages = [...messages, userMsg];
    setMessages(newMessages);
    setInput("");
    setLoading(true);
    try {
      const apiMessages = newMessages.map((m) => ({ role: m.role, content: m.content }));
      const reply = await callAPI(apiMessages);
      setMessages([...newMessages, { role: "assistant", content: reply }]);
    } catch (e) {
      setMessages([...newMessages, { role: "assistant", content: "❌ Error connecting. Please try again." }]);
    }
    setLoading(false);
  };

  const generatePaper = async () => {
    const prompt = `Generate a complete ICAI-style question paper for:
Subject: ${paperConfig.subject}
Level: ${paperConfig.level}
Total Marks: ${paperConfig.marks}
Difficulty: ${paperConfig.difficulty}
${paperConfig.topics ? `Focus Topics: ${paperConfig.topics}` : ""}

Include: Proper header, instructions, sections (MCQ/Short/Long/Case Study as applicable), marks per question, and brief examiner hints in [brackets]. Make it realistic like an actual ICAI exam paper.`;

    setMode("chat");
    await sendChat(prompt);
  };

  const handleFileUpload = (e) => {
    const file = e.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = (ev) => {
      setUploadedImage(file.name);
      setUploadedImageData(ev.target.result.split(",")[1]);
    };
    reader.readAsDataURL(file);
  };

  const checkAnswer = async () => {
    if (!checkText.trim() && !uploadedImageData) return;

    let userContent;
    if (uploadedImageData) {
      userContent = [
        { type: "image", source: { type: "base64", media_type: "image/jpeg", data: uploadedImageData } },
        {
          type: "text",
          text: `Please check this handwritten/typed answer${checkSubject ? ` for ${checkSubject}` : ""}. Act as an ICAI examiner: award marks, highlight correct/wrong parts, provide the model answer with full working, and give improvement tips.`,
        },
      ];
    } else {
      userContent = `Please check this answer${checkSubject ? ` for ${checkSubject}` : ""}:\n\n${checkText}\n\nAct as an ICAI examiner: award marks out of the likely total, highlight correct (✅), partially correct (⚠️), wrong (❌) parts, provide model answer with full working, and give improvement tips.`;
    }

    setMode("chat");
    const newMessages = [...messages, { role: "user", content: typeof userContent === "string" ? userContent : "[Answer image uploaded for checking]" }];
    setMessages(newMessages);
    setLoading(true);
    setCheckText("");
    setUploadedImage(null);
    setUploadedImageData(null);

    try {
      const apiMessages = [
        ...messages.map((m) => ({ role: m.role, content: m.content })),
        { role: "user", content: userContent },
      ];
      const reply = await callAPI(apiMessages);
      setMessages([...newMessages, { role: "assistant", content: reply }]);
    } catch (e) {
      setMessages([...newMessages, { role: "assistant", content: "❌ Error. Please try again." }]);
    }
    setLoading(false);
  };

  const renderMarkdown = (text) => {
    if (!text) return "";
    return text
      .replace(/\*\*(.+?)\*\*/g, '<strong>$1</strong>')
      .replace(/\*(.+?)\*/g, '<em>$1</em>')
      .replace(/^### (.+)$/gm, '<h3 style="color:#f0c040;margin:12px 0 6px;font-size:1rem;">$1</h3>')
      .replace(/^## (.+)$/gm, '<h2 style="color:#f0c040;margin:14px 0 8px;font-size:1.1rem;">$1</h2>')
      .replace(/^# (.+)$/gm, '<h1 style="color:#f0c040;margin:16px 0 8px;font-size:1.2rem;">$1</h1>')
      .replace(/^---$/gm, '<hr style="border:1px solid #2a3a5c;margin:12px 0;">')
      .replace(/^- (.+)$/gm, '<li style="margin:3px 0 3px 16px;list-style:disc;">$1</li>')
      .replace(/^\d+\. (.+)$/gm, '<li style="margin:3px 0 3px 16px;">$1</li>')
      .replace(/`([^`]+)`/g, '<code style="background:#1a2744;padding:2px 6px;border-radius:4px;color:#7dd3fc;font-size:0.85em;">$1</code>')
      .replace(/\n/g, '<br>');
  };

  return (
    <div style={{
      minHeight: "100vh",
      background: "linear-gradient(135deg, #060d1f 0%, #0a1628 50%, #0d1f3c 100%)",
      fontFamily: "'Georgia', serif",
      color: "#e8e4d4",
      display: "flex",
      flexDirection: "column",
    }}>
      {/* Header */}
      <div style={{
        background: "linear-gradient(90deg, #0a1628, #12254a)",
        borderBottom: "2px solid #c9a227",
        padding: "16px 24px",
        display: "flex",
        alignItems: "center",
        gap: "16px",
        boxShadow: "0 4px 20px rgba(201,162,39,0.15)",
      }}>
        <div style={{
          width: "48px", height: "48px",
          background: "linear-gradient(135deg, #c9a227, #f0c040)",
          borderRadius: "12px",
          display: "flex", alignItems: "center", justifyContent: "center",
          fontSize: "24px", boxShadow: "0 0 20px rgba(201,162,39,0.4)",
        }}>🎓</div>
        <div>
          <div style={{ fontSize: "1.5rem", fontWeight: "bold", color: "#f0c040", letterSpacing: "0.05em" }}>CA GURU</div>
          <div style={{ fontSize: "0.75rem", color: "#94a3b8", letterSpacing: "0.1em" }}>YOUR ICAI EXAM PREPARATION PARTNER</div>
        </div>
        <div style={{ marginLeft: "auto", display: "flex", gap: "8px", flexWrap: "wrap" }}>
          {MODES.map((m) => (
            <button
              key={m.id}
              onClick={() => setMode(m.id)}
              style={{
                padding: "8px 16px",
                borderRadius: "8px",
                border: mode === m.id ? "2px solid #c9a227" : "2px solid #1e3a5f",
                background: mode === m.id ? "linear-gradient(135deg, #c9a227, #f0c040)" : "transparent",
                color: mode === m.id ? "#060d1f" : "#94a3b8",
                fontWeight: "600",
                cursor: "pointer",
                fontSize: "0.8rem",
                transition: "all 0.2s",
              }}
            >{m.label}</button>
          ))}
        </div>
      </div>

      {/* Main Content */}
      <div style={{ display: "flex", flex: 1, overflow: "hidden", height: "calc(100vh - 90px)" }}>

        {/* Sidebar */}
        <div style={{
          width: "220px", minWidth: "220px",
          background: "rgba(10,22,40,0.8)",
          borderRight: "1px solid #1e3a5f",
          padding: "16px",
          overflowY: "auto",
          display: "flex", flexDirection: "column", gap: "16px",
        }}>
          <div>
            <div style={{ fontSize: "0.65rem", color: "#c9a227", letterSpacing: "0.15em", marginBottom: "10px" }}>QUICK TOPICS</div>
            {QUICK_PROMPTS.map((q, i) => (
              <button
                key={i}
                onClick={() => { setMode("chat"); sendChat(q); }}
                style={{
                  width: "100%", textAlign: "left",
                  background: "rgba(30,58,95,0.3)",
                  border: "1px solid #1e3a5f",
                  borderRadius: "8px",
                  padding: "8px 10px",
                  color: "#94a3b8",
                  fontSize: "0.72rem",
                  cursor: "pointer",
                  marginBottom: "6px",
                  lineHeight: "1.4",
                  transition: "all 0.2s",
                }}
                onMouseOver={(e) => { e.target.style.borderColor = "#c9a227"; e.target.style.color = "#e8e4d4"; }}
                onMouseOut={(e) => { e.target.style.borderColor = "#1e3a5f"; e.target.style.color = "#94a3b8"; }}
              >{q}</button>
            ))}
          </div>
          <div style={{ padding: "12px", background: "rgba(201,162,39,0.08)", borderRadius: "10px", border: "1px solid rgba(201,162,39,0.2)" }}>
            <div style={{ fontSize: "0.65rem", color: "#c9a227", letterSpacing: "0.1em", marginBottom: "8px" }}>📊 COVERS</div>
            {["Foundation", "Inter (Old & New)", "Final (Old & New)", "Direct Tax", "GST & Customs", "Company Law", "Audit & SA", "Financial Reporting"].map((s) => (
              <div key={s} style={{ fontSize: "0.68rem", color: "#64748b", marginBottom: "4px" }}>✓ {s}</div>
            ))}
          </div>
        </div>

        {/* Main Panel */}
        <div style={{ flex: 1, display: "flex", flexDirection: "column", overflow: "hidden" }}>

          {/* Chat Mode */}
          {mode === "chat" && (
            <>
              <div style={{ flex: 1, overflowY: "auto", padding: "20px", display: "flex", flexDirection: "column", gap: "16px" }}>
                {messages.map((msg, i) => (
                  <div key={i} style={{ display: "flex", justifyContent: msg.role === "user" ? "flex-end" : "flex-start" }}>
                    {msg.role === "assistant" && (
                      <div style={{
                        width: "36px", height: "36px", minWidth: "36px",
                        background: "linear-gradient(135deg, #c9a227, #f0c040)",
                        borderRadius: "50%", display: "flex", alignItems: "center",
                        justifyContent: "center", fontSize: "16px", marginRight: "10px", alignSelf: "flex-start",
                      }}>🎓</div>
                    )}
                    <div style={{
                      maxWidth: "80%",
                      padding: "14px 18px",
                      borderRadius: msg.role === "user" ? "18px 18px 4px 18px" : "18px 18px 18px 4px",
                      background: msg.role === "user"
                        ? "linear-gradient(135deg, #1e3a5f, #2a4f7c)"
                        : "rgba(255,255,255,0.04)",
                      border: msg.role === "user" ? "1px solid #2a5fa0" : "1px solid rgba(255,255,255,0.08)",
                      fontSize: "0.88rem",
                      lineHeight: "1.7",
                      boxShadow: "0 2px 12px rgba(0,0,0,0.3)",
                    }}>
                      <div dangerouslySetInnerHTML={{ __html: renderMarkdown(msg.content) }} />
                    </div>
                  </div>
                ))}
                {loading && (
                  <div style={{ display: "flex", alignItems: "center", gap: "10px" }}>
                    <div style={{
                      width: "36px", height: "36px",
                      background: "linear-gradient(135deg, #c9a227, #f0c040)",
                      borderRadius: "50%", display: "flex", alignItems: "center", justifyContent: "center", fontSize: "16px",
                    }}>🎓</div>
                    <div style={{
                      padding: "14px 18px", borderRadius: "18px 18px 18px 4px",
                      background: "rgba(255,255,255,0.04)", border: "1px solid rgba(255,255,255,0.08)",
                      display: "flex", gap: "6px", alignItems: "center",
                    }}>
                      {[0, 1, 2].map((d) => (
                        <div key={d} style={{
                          width: "8px", height: "8px", borderRadius: "50%",
                          background: "#c9a227",
                          animation: "pulse 1.2s ease-in-out infinite",
                          animationDelay: `${d * 0.3}s`,
                        }} />
                      ))}
                    </div>
                  </div>
                )}
                <div ref={chatEndRef} />
              </div>
              <div style={{
                padding: "16px 20px",
                background: "rgba(6,13,31,0.9)",
                borderTop: "1px solid #1e3a5f",
                display: "flex", gap: "12px",
              }}>
                <input
                  value={input}
                  onChange={(e) => setInput(e.target.value)}
                  onKeyDown={(e) => e.key === "Enter" && !e.shiftKey && sendChat(input)}
                  placeholder="Ask anything — GST, Income Tax, Auditing, Company Law, FR..."
                  style={{
                    flex: 1, padding: "13px 18px",
                    background: "rgba(255,255,255,0.05)",
                    border: "2px solid #1e3a5f",
                    borderRadius: "12px",
                    color: "#e8e4d4",
                    fontSize: "0.88rem",
                    outline: "none",
                    fontFamily: "Georgia, serif",
                    transition: "border-color 0.2s",
                  }}
                  onFocus={(e) => e.target.style.borderColor = "#c9a227"}
                  onBlur={(e) => e.target.style.borderColor = "#1e3a5f"}
                />
                <button
                  onClick={() => sendChat(input)}
                  disabled={loading || !input.trim()}
                  style={{
                    padding: "13px 22px",
                    background: loading || !input.trim() ? "#1e3a5f" : "linear-gradient(135deg, #c9a227, #f0c040)",
                    color: loading || !input.trim() ? "#64748b" : "#060d1f",
                    border: "none", borderRadius: "12px",
                    fontWeight: "700", fontSize: "0.88rem",
                    cursor: loading || !input.trim() ? "not-allowed" : "pointer",
                    transition: "all 0.2s",
                  }}
                >Send ↑</button>
              </div>
            </>
          )}

          {/* Question Paper Mode */}
          {mode === "paper" && (
            <div style={{ flex: 1, overflowY: "auto", padding: "24px" }}>
              <div style={{
                maxWidth: "700px", margin: "0 auto",
                background: "rgba(255,255,255,0.03)",
                border: "1px solid rgba(201,162,39,0.3)",
                borderRadius: "16px", padding: "28px",
              }}>
                <h2 style={{ color: "#f0c040", marginBottom: "4px", fontSize: "1.3rem" }}>📝 Generate Question Paper</h2>
                <p style={{ color: "#64748b", fontSize: "0.8rem", marginBottom: "24px" }}>ICAI-style paper with marking scheme</p>

                {[
                  { label: "Subject", key: "subject", type: "select", options: PAPER_SUBJECTS },
                  { label: "Level", key: "level", type: "select", options: ["CA Foundation", "CA Inter", "CA Final"] },
                  { label: "Total Marks", key: "marks", type: "select", options: ["40", "50", "60", "80", "100"] },
                  { label: "Difficulty", key: "difficulty", type: "select", options: ["Easy", "Moderate", "Hard", "Mixed (like ICAI)"] },
                ].map(({ label, key, type, options }) => (
                  <div key={key} style={{ marginBottom: "18px" }}>
                    <label style={{ display: "block", color: "#c9a227", fontSize: "0.78rem", marginBottom: "6px", letterSpacing: "0.08em" }}>{label.toUpperCase()}</label>
                    <select
                      value={paperConfig[key]}
                      onChange={(e) => setPaperConfig({ ...paperConfig, [key]: e.target.value })}
                      style={{
                        width: "100%", padding: "10px 14px",
                        background: "rgba(255,255,255,0.05)",
                        border: "2px solid #1e3a5f",
                        borderRadius: "10px",
                        color: "#e8e4d4",
                        fontSize: "0.85rem",
                        outline: "none",
                      }}
                    >
                      {options.map((o) => <option key={o} value={o} style={{ background: "#0a1628" }}>{o}</option>)}
                    </select>
                  </div>
                ))}

                <div style={{ marginBottom: "24px" }}>
                  <label style={{ display: "block", color: "#c9a227", fontSize: "0.78rem", marginBottom: "6px", letterSpacing: "0.08em" }}>SPECIFIC TOPICS (OPTIONAL)</label>
                  <input
                    value={paperConfig.topics}
                    onChange={(e) => setPaperConfig({ ...paperConfig, topics: e.target.value })}
                    placeholder="e.g., Section 44AD, GSTR-3B, SA 700, Ind AS 115..."
                    style={{
                      width: "100%", padding: "10px 14px",
                      background: "rgba(255,255,255,0.05)",
                      border: "2px solid #1e3a5f",
                      borderRadius: "10px",
                      color: "#e8e4d4", fontSize: "0.85rem",
                      outline: "none", boxSizing: "border-box",
                    }}
                  />
                </div>

                <button
                  onClick={generatePaper}
                  disabled={loading}
                  style={{
                    width: "100%", padding: "14px",
                    background: "linear-gradient(135deg, #c9a227, #f0c040)",
                    color: "#060d1f", border: "none",
                    borderRadius: "12px", fontWeight: "700",
                    fontSize: "1rem", cursor: "pointer",
                    letterSpacing: "0.05em",
                  }}
                >🎯 Generate Question Paper</button>
              </div>
            </div>
          )}

          {/* Answer Check Mode */}
          {mode === "check" && (
            <div style={{ flex: 1, overflowY: "auto", padding: "24px" }}>
              <div style={{
                maxWidth: "700px", margin: "0 auto",
                background: "rgba(255,255,255,0.03)",
                border: "1px solid rgba(201,162,39,0.3)",
                borderRadius: "16px", padding: "28px",
              }}>
                <h2 style={{ color: "#f0c040", marginBottom: "4px", fontSize: "1.3rem" }}>✅ Check My Answer</h2>
                <p style={{ color: "#64748b", fontSize: "0.8rem", marginBottom: "24px" }}>Get marks, corrections & model answer from CA Guru</p>

                <div style={{ marginBottom: "18px" }}>
                  <label style={{ display: "block", color: "#c9a227", fontSize: "0.78rem", marginBottom: "6px", letterSpacing: "0.08em" }}>SUBJECT / QUESTION (OPTIONAL)</label>
                  <input
                    value={checkSubject}
                    onChange={(e) => setCheckSubject(e.target.value)}
                    placeholder="e.g., GST Input Tax Credit question, or paste the original question..."
                    style={{
                      width: "100%", padding: "10px 14px",
                      background: "rgba(255,255,255,0.05)",
                      border: "2px solid #1e3a5f", borderRadius: "10px",
                      color: "#e8e4d4", fontSize: "0.85rem", outline: "none", boxSizing: "border-box",
                    }}
                  />
                </div>

                <div style={{ marginBottom: "18px" }}>
                  <label style={{ display: "block", color: "#c9a227", fontSize: "0.78rem", marginBottom: "6px", letterSpacing: "0.08em" }}>TYPE YOUR ANSWER</label>
                  <textarea
                    value={checkText}
                    onChange={(e) => setCheckText(e.target.value)}
                    placeholder="Paste or type your answer here. Include workings, calculations, journal entries, etc..."
                    rows={10}
                    style={{
                      width: "100%", padding: "12px 14px",
                      background: "rgba(255,255,255,0.05)",
                      border: "2px solid #1e3a5f", borderRadius: "10px",
                      color: "#e8e4d4", fontSize: "0.85rem",
                      outline: "none", resize: "vertical",
                      lineHeight: "1.6", boxSizing: "border-box",
                      fontFamily: "Georgia, serif",
                    }}
                  />
                </div>

                <div style={{
                  marginBottom: "24px", padding: "16px",
                  border: "2px dashed #1e3a5f", borderRadius: "10px",
                  textAlign: "center", cursor: "pointer",
                  transition: "border-color 0.2s",
                }}
                  onClick={() => fileInputRef.current?.click()}
                  onMouseOver={(e) => e.currentTarget.style.borderColor = "#c9a227"}
                  onMouseOut={(e) => e.currentTarget.style.borderColor = "#1e3a5f"}
                >
                  <input ref={fileInputRef} type="file" accept="image/*" onChange={handleFileUpload} style={{ display: "none" }} />
                  {uploadedImage ? (
                    <div style={{ color: "#c9a227" }}>📎 {uploadedImage} <span style={{ color: "#64748b", fontSize: "0.75rem" }}>(click to change)</span></div>
                  ) : (
                    <div style={{ color: "#64748b" }}>
                      <div style={{ fontSize: "1.5rem", marginBottom: "6px" }}>📷</div>
                      <div style={{ fontSize: "0.82rem" }}>Upload handwritten answer image</div>
                      <div style={{ fontSize: "0.72rem", color: "#374151", marginTop: "4px" }}>JPG, PNG supported</div>
                    </div>
                  )}
                </div>

                <button
                  onClick={checkAnswer}
                  disabled={loading || (!checkText.trim() && !uploadedImageData)}
                  style={{
                    width: "100%", padding: "14px",
                    background: loading || (!checkText.trim() && !uploadedImageData) ? "#1e3a5f" : "linear-gradient(135deg, #c9a227, #f0c040)",
                    color: loading || (!checkText.trim() && !uploadedImageData) ? "#64748b" : "#060d1f",
                    border: "none", borderRadius: "12px",
                    fontWeight: "700", fontSize: "1rem",
                    cursor: "pointer", letterSpacing: "0.05em",
                  }}
                >🔍 Check My Answer</button>
              </div>
            </div>
          )}
        </div>
      </div>

      <style>{`
        @keyframes pulse {
          0%, 100% { opacity: 0.3; transform: scale(0.8); }
          50% { opacity: 1; transform: scale(1); }
        }
        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: transparent; }
        ::-webkit-scrollbar-thumb { background: #1e3a5f; border-radius: 3px; }
        ::-webkit-scrollbar-thumb:hover { background: #c9a227; }
        select option { background: #0a1628; color: #e8e4d4; }
      `}</style>
    </div>
  );
}
