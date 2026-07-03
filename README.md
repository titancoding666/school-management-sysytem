# school-management-sysytem
import streamlit as st
import json
from pathlib import Path

# ── Page config ──────────────────────────────────────────────────────────────
st.set_page_config(
    page_title="School Management System",
    page_icon="🎓",
    layout="wide",
    initial_sidebar_state="expanded",
)

# ── Custom CSS ────────────────────────────────────────────────────────────────
st.markdown("""
<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Playfair+Display:wght@700&display=swap');

/* ── Background & base ── */
html, body, [data-testid="stAppViewContainer"] {
    background: linear-gradient(135deg, #0f0c29 0%, #302b63 50%, #24243e 100%);
    min-height: 100vh;
    font-family: 'Inter', sans-serif;
}

[data-testid="stSidebar"] {
    background: linear-gradient(180deg, #1a1740 0%, #12103a 100%) !important;
    border-right: 1px solid rgba(255,255,255,0.08);
}

/* ── Main content area ── */
[data-testid="stMainBlockContainer"] {
    padding: 2rem 2.5rem;
}

/* ── Hero banner ── */
.hero {
    background: linear-gradient(135deg, rgba(99,93,255,0.35) 0%, rgba(0,212,255,0.2) 100%);
    border: 1px solid rgba(255,255,255,0.12);
    border-radius: 20px;
    padding: 2.5rem 3rem;
    margin-bottom: 2rem;
    text-align: center;
    backdrop-filter: blur(12px);
}
.hero h1 {
    font-family: 'Playfair Display', serif;
    font-size: 2.8rem;
    font-weight: 700;
    background: linear-gradient(90deg, #a78bfa, #60a5fa, #34d399);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    margin: 0 0 0.4rem 0;
}
.hero p {
    color: rgba(255,255,255,0.6);
    font-size: 1rem;
    margin: 0;
}

/* ── Stat cards ── */
.stat-row { display: flex; gap: 1rem; margin-bottom: 2rem; flex-wrap: wrap; }
.stat-card {
    flex: 1; min-width: 140px;
    background: rgba(255,255,255,0.06);
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: 14px;
    padding: 1.2rem 1.5rem;
    text-align: center;
    transition: transform 0.2s;
}
.stat-card:hover { transform: translateY(-3px); }
.stat-card .num  { font-size: 2rem; font-weight: 700; color: #a78bfa; }
.stat-card .lbl  { font-size: 0.78rem; color: rgba(255,255,255,0.5); margin-top: 4px; letter-spacing: .05em; text-transform: uppercase; }

/* ── Section headings ── */
.sec-head {
    font-size: 1.1rem; font-weight: 600;
    color: rgba(255,255,255,0.9);
    margin: 0 0 1rem 0;
    display: flex; align-items: center; gap: 8px;
}
.sec-head span { font-size: 1.3rem; }

/* ── Glass card ── */
.glass-card {
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: 16px;
    padding: 1.5rem;
    margin-bottom: 1.2rem;
}

/* ── Result card ── */
.result-card {
    background: linear-gradient(135deg, rgba(99,93,255,0.2), rgba(0,212,255,0.1));
    border: 1px solid rgba(167,139,250,0.35);
    border-radius: 16px;
    padding: 1.5rem 2rem;
    margin-top: 1rem;
}
.result-card .name { font-size: 1.4rem; font-weight: 700; color: #a78bfa; margin-bottom: .5rem; }
.result-card .row  { display: flex; justify-content: space-between; padding: .35rem 0; border-bottom: 1px solid rgba(255,255,255,0.06); color: rgba(255,255,255,0.75); font-size: .9rem; }
.result-card .row:last-child { border: none; }
.result-card .key  { color: rgba(255,255,255,0.45); }
.badge { display: inline-block; padding: 2px 10px; border-radius: 20px; font-size: .75rem; font-weight: 600; }
.badge-pass { background: rgba(52,211,153,0.2); color: #34d399; border: 1px solid rgba(52,211,153,0.4); }
.badge-fail { background: rgba(248,113,113,0.2); color: #f87171; border: 1px solid rgba(248,113,113,0.4); }

/* ── Table ── */
.tbl { width: 100%; border-collapse: collapse; font-size: .88rem; }
.tbl th { color: rgba(255,255,255,0.4); font-weight: 500; text-align: left; padding: .5rem .8rem; border-bottom: 1px solid rgba(255,255,255,0.08); font-size: .75rem; text-transform: uppercase; letter-spacing: .06em; }
.tbl td { color: rgba(255,255,255,0.8); padding: .55rem .8rem; border-bottom: 1px solid rgba(255,255,255,0.05); }
.tbl tr:last-child td { border: none; }
.tbl tr:hover td { background: rgba(255,255,255,0.03); }
.pill { display: inline-block; padding: 2px 9px; border-radius: 12px; font-size: .72rem; font-weight: 600; background: rgba(96,165,250,0.15); color: #60a5fa; border: 1px solid rgba(96,165,250,0.3); }
.pill-purple { background: rgba(167,139,250,0.15); color: #a78bfa; border-color: rgba(167,139,250,0.3); }

/* ── Success / error toasts ── */
.toast-ok  { background: rgba(52,211,153,0.15); border: 1px solid rgba(52,211,153,0.35); border-radius: 12px; padding: .8rem 1.2rem; color: #34d399; font-weight: 500; margin-top: .8rem; }
.toast-err { background: rgba(248,113,113,0.15); border: 1px solid rgba(248,113,113,0.35); border-radius: 12px; padding: .8rem 1.2rem; color: #f87171; font-weight: 500; margin-top: .8rem; }

/* ── Streamlit widget overrides ── */
label, .stTextInput label, .stNumberInput label { color: rgba(255,255,255,0.65) !important; font-size: .85rem !important; }
input, [data-testid="stTextInput"] input, [data-testid="stNumberInput"] input {
    background: rgba(255,255,255,0.07) !important;
    border: 1px solid rgba(255,255,255,0.15) !important;
    border-radius: 10px !important;
    color: #fff !important;
}
input:focus { border-color: #a78bfa !important; box-shadow: 0 0 0 2px rgba(167,139,250,0.25) !important; }
[data-testid="stSelectbox"] > div > div {
    background: rgba(255,255,255,0.07) !important;
    border: 1px solid rgba(255,255,255,0.15) !important;
    border-radius: 10px !important;
    color: #fff !important;
}
.stButton > button {
    background: linear-gradient(135deg, #635dff, #a78bfa) !important;
    border: none !important;
    border-radius: 10px !important;
    color: #fff !important;
    font-weight: 600 !important;
    padding: .55rem 1.8rem !important;
    width: 100% !important;
    transition: opacity .2s !important;
}
.stButton > button:hover { opacity: .85 !important; }
[data-testid="stSidebarNav"] { display: none; }

/* sidebar nav buttons */
.nav-btn {
    width: 100%;
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(255,255,255,0.08);
    border-radius: 12px;
    color: rgba(255,255,255,0.75);
    padding: .75rem 1rem;
    margin-bottom: .5rem;
    cursor: pointer;
    font-size: .9rem;
    font-weight: 500;
    text-align: left;
    display: flex; align-items: center; gap: 10px;
    transition: all .2s;
}
.nav-btn:hover, .nav-btn.active {
    background: linear-gradient(135deg, rgba(99,93,255,0.3), rgba(167,139,250,0.2));
    border-color: rgba(167,139,250,0.4);
    color: #fff;
}
</style>
""", unsafe_allow_html=True)

# ── Data layer ────────────────────────────────────────────────────────────────
DB = "school_data.json"

def load_data():
    if Path(DB).exists():
        content = Path(DB).read_text()
        if content.strip():
            return json.loads(content)
    return {"students": [], "teachers": []}

def save_data(data):
    Path(DB).write_text(json.dumps(data, indent=4))

def validate_email(email):
    return "@" in email and "." in email

if "data" not in st.session_state:
    st.session_state.data = load_data()

data = st.session_state.data

# ── Sidebar ───────────────────────────────────────────────────────────────────
with st.sidebar:
    st.markdown("""
    <div style="text-align:center; padding: 1.5rem 0 1rem;">
        <div style="font-size:3rem;">🎓</div>
        <div style="font-size:1rem; font-weight:700; color:#a78bfa; letter-spacing:.05em;">SMS Portal</div>
        <div style="font-size:.72rem; color:rgba(255,255,255,0.35); margin-top:4px;">School Management System</div>
    </div>
    <hr style="border:none; border-top:1px solid rgba(255,255,255,0.08); margin-bottom:1.2rem;">
    """, unsafe_allow_html=True)

    pages = [
        ("🏠", "Dashboard"),
        ("🎒", "Register Student"),
        ("👩‍🏫", "Register Teacher"),
        ("📝", "Add Grade"),
        ("🔍", "Student Details"),
        ("🏫", "Teacher Details"),
        ("📊", "All Records"),
    ]

    if "page" not in st.session_state:
        st.session_state.page = "Dashboard"

    for icon, label in pages:
        active = "active" if st.session_state.page == label else ""
        if st.button(f"{icon}  {label}", key=f"nav_{label}"):
            st.session_state.page = label
        st.markdown("", unsafe_allow_html=True)

    st.markdown("""
    <hr style="border:none; border-top:1px solid rgba(255,255,255,0.08); margin:1rem 0 .8rem;">
    <div style="font-size:.72rem; color:rgba(255,255,255,0.25); text-align:center;">
        Built with Python &amp; Streamlit
    </div>
    """, unsafe_allow_html=True)

page = st.session_state.page

# ── Hero ──────────────────────────────────────────────────────────────────────
st.markdown("""
<div class="hero">
    <h1>🎓 School Management System</h1>
    <p>Manage students, teachers, and academic records — all in one place</p>
</div>
""", unsafe_allow_html=True)

# ── Stats row ────────────────────────────────────────────────────────────────
total_s = len(data["students"])
total_t = len(data["teachers"])
total_g = sum(len(s.get("grades", {})) for s in data["students"])
avg_all = []
for s in data["students"]:
    g = s.get("grades", {})
    if g:
        avg_all.append(sum(g.values()) / len(g))
overall_avg = f"{sum(avg_all)/len(avg_all):.1f}" if avg_all else "—"

st.markdown(f"""
<div class="stat-row">
  <div class="stat-card"><div class="num">{total_s}</div><div class="lbl">Students</div></div>
  <div class="stat-card"><div class="num">{total_t}</div><div class="lbl">Teachers</div></div>
  <div class="stat-card"><div class="num">{total_g}</div><div class="lbl">Grades Logged</div></div>
  <div class="stat-card"><div class="num">{overall_avg}</div><div class="lbl">Avg Score</div></div>
</div>
""", unsafe_allow_html=True)

# ══════════════════════════════════════════════════════════════════════════════
# DASHBOARD
# ══════════════════════════════════════════════════════════════════════════════
if page == "Dashboard":
    col1, col2 = st.columns(2)

    with col1:
        st.markdown('<div class="sec-head"><span>🎒</span> Recent Students</div>', unsafe_allow_html=True)
        recent_s = data["students"][-5:][::-1]
        if recent_s:
            rows = "".join(
                f'<tr><td>{s["name"]}</td><td><span class="pill pill-purple">{s["roll_no"]}</span></td><td>{s["age"]}</td></tr>'
                for s in recent_s
            )
            st.markdown(f'<div class="glass-card"><table class="tbl"><thead><tr><th>Name</th><th>Roll No</th><th>Age</th></tr></thead><tbody>{rows}</tbody></table></div>', unsafe_allow_html=True)
        else:
            st.markdown('<div class="glass-card" style="color:rgba(255,255,255,0.4); text-align:center; padding:2rem;">No students registered yet.</div>', unsafe_allow_html=True)

    with col2:
        st.markdown('<div class="sec-head"><span>👩‍🏫</span> Recent Teachers</div>', unsafe_allow_html=True)
        recent_t = data["teachers"][-5:][::-1]
        if recent_t:
            rows = "".join(
                f'<tr><td>{t["name"]}</td><td><span class="pill">{t["emp_id"]}</span></td><td>{t["subject"]}</td></tr>'
                for t in recent_t
            )
            st.markdown(f'<div class="glass-card"><table class="tbl"><thead><tr><th>Name</th><th>Emp ID</th><th>Subject</th></tr></thead><tbody>{rows}</tbody></table></div>', unsafe_allow_html=True)
        else:
            st.markdown('<div class="glass-card" style="color:rgba(255,255,255,0.4); text-align:center; padding:2rem;">No teachers registered yet.</div>', unsafe_allow_html=True)

# ══════════════════════════════════════════════════════════════════════════════
# REGISTER STUDENT
# ══════════════════════════════════════════════════════════════════════════════
elif page == "Register Student":
    st.markdown('<div class="sec-head"><span>🎒</span> Register New Student</div>', unsafe_allow_html=True)
    st.markdown('<div class="glass-card">', unsafe_allow_html=True)

    c1, c2 = st.columns(2)
    with c1:
        name    = st.text_input("Full Name", placeholder="e.g. Rahul Sharma")
        email   = st.text_input("Email Address", placeholder="rahul@school.com")
    with c2:
        age     = st.number_input("Age", min_value=5, max_value=30, value=16)
        roll_no = st.text_input("Roll Number", placeholder="e.g. STU-001")

    if st.button("✅  Register Student"):
        if not name or not email or not roll_no:
            st.markdown('<div class="toast-err">⚠️ Please fill all fields.</div>', unsafe_allow_html=True)
        elif not validate_email(email):
            st.markdown('<div class="toast-err">⚠️ Invalid email address.</div>', unsafe_allow_html=True)
        elif any(s["roll_no"] == roll_no for s in data["students"]):
            st.markdown('<div class="toast-err">⚠️ A student with this roll number already exists.</div>', unsafe_allow_html=True)
        else:
            data["students"].append({"name": name, "age": int(age), "email": email, "roll_no": roll_no, "grades": {}})
            save_data(data)
            st.markdown(f'<div class="toast-ok">🎉 Student <b>{name}</b> registered successfully!</div>', unsafe_allow_html=True)

    st.markdown('</div>', unsafe_allow_html=True)

# ══════════════════════════════════════════════════════════════════════════════
# REGISTER TEACHER
# ══════════════════════════════════════════════════════════════════════════════
elif page == "Register Teacher":
    st.markdown('<div class="sec-head"><span>👩‍🏫</span> Register New Teacher</div>', unsafe_allow_html=True)
    st.markdown('<div class="glass-card">', unsafe_allow_html=True)

    c1, c2 = st.columns(2)
    with c1:
        name    = st.text_input("Full Name", placeholder="e.g. Priya Verma")
        email   = st.text_input("Email Address", placeholder="priya@school.com")
        emp_id  = st.text_input("Employee ID", placeholder="e.g. TCH-001")
    with c2:
        age     = st.number_input("Age", min_value=21, max_value=70, value=35)
        subject = st.text_input("Subject", placeholder="e.g. Mathematics")

    if st.button("✅  Register Teacher"):
        if not name or not email or not emp_id or not subject:
            st.markdown('<div class="toast-err">⚠️ Please fill all fields.</div>', unsafe_allow_html=True)
        elif not validate_email(email):
            st.markdown('<div class="toast-err">⚠️ Invalid email address.</div>', unsafe_allow_html=True)
        elif any(t["emp_id"] == emp_id for t in data["teachers"]):
            st.markdown('<div class="toast-err">⚠️ A teacher with this Employee ID already exists.</div>', unsafe_allow_html=True)
        else:
            data["teachers"].append({"name": name, "age": int(age), "email": email, "emp_id": emp_id, "subject": subject})
            save_data(data)
            st.markdown(f'<div class="toast-ok">🎉 Teacher <b>{name}</b> registered successfully!</div>', unsafe_allow_html=True)

    st.markdown('</div>', unsafe_allow_html=True)

# ══════════════════════════════════════════════════════════════════════════════
# ADD GRADE
# ══════════════════════════════════════════════════════════════════════════════
elif page == "Add Grade":
    st.markdown('<div class="sec-head"><span>📝</span> Add / Update Grade</div>', unsafe_allow_html=True)
    st.markdown('<div class="glass-card">', unsafe_allow_html=True)

    roll_no = st.text_input("Student Roll Number", placeholder="e.g. STU-001")
    c1, c2 = st.columns(2)
    with c1:
        subject = st.text_input("Subject", placeholder="e.g. Physics")
    with c2:
        marks   = st.number_input("Marks (out of 100)", min_value=0.0, max_value=100.0, value=75.0, step=0.5)

    if st.button("📝  Save Grade"):
        found = False
        for s in data["students"]:
            if s["roll_no"] == roll_no:
                s["grades"][subject] = marks
                save_data(data)
                st.markdown(f'<div class="toast-ok">✅ Grade saved — <b>{subject}</b>: <b>{marks}</b> for {s["name"]}</div>', unsafe_allow_html=True)
                found = True
                break
        if not found:
            st.markdown('<div class="toast-err">⚠️ Student not found. Check the roll number.</div>', unsafe_allow_html=True)

    st.markdown('</div>', unsafe_allow_html=True)

# ══════════════════════════════════════════════════════════════════════════════
# STUDENT DETAILS
# ══════════════════════════════════════════════════════════════════════════════
elif page == "Student Details":
    st.markdown('<div class="sec-head"><span>🔍</span> Student Details</div>', unsafe_allow_html=True)
    st.markdown('<div class="glass-card">', unsafe_allow_html=True)
    roll_no = st.text_input("Enter Roll Number", placeholder="e.g. STU-001")
    search  = st.button("🔍  Search")
    st.markdown('</div>', unsafe_allow_html=True)

    if search:
        found = None
        for s in data["students"]:
            if s["roll_no"] == roll_no:
                found = s; break
        if not found:
            st.markdown('<div class="toast-err">⚠️ No student found with this roll number.</div>', unsafe_allow_html=True)
        else:
            grades = found.get("grades", {})
            avg    = sum(grades.values()) / len(grades) if grades else 0
            badge  = '<span class="badge badge-pass">Pass</span>' if avg >= 40 else '<span class="badge badge-fail">Fail</span>'
            grade_rows = "".join(
                f'<div class="row"><span class="key">{subj}</span><span>{mk:.1f}/100</span></div>'
                for subj, mk in grades.items()
            ) if grades else '<div class="row"><span class="key">No grades yet</span><span>—</span></div>'

            st.markdown(f"""
            <div class="result-card">
                <div class="name">👤 {found['name']} {badge}</div>
                <div class="row"><span class="key">Roll Number</span><span>{found['roll_no']}</span></div>
                <div class="row"><span class="key">Age</span><span>{found['age']}</span></div>
                <div class="row"><span class="key">Email</span><span>{found['email']}</span></div>
                <div style="margin:.8rem 0 .4rem; font-size:.8rem; color:rgba(255,255,255,0.4); text-transform:uppercase; letter-spacing:.07em;">Grades</div>
                {grade_rows}
                <div class="row" style="margin-top:.5rem; border-top:1px solid rgba(255,255,255,0.1); padding-top:.5rem;">
                    <span class="key">Average Score</span>
                    <span style="font-size:1.1rem; font-weight:700; color:#a78bfa;">{avg:.1f}</span>
                </div>
            </div>
            """, unsafe_allow_html=True)

# ══════════════════════════════════════════════════════════════════════════════
# TEACHER DETAILS
# ══════════════════════════════════════════════════════════════════════════════
elif page == "Teacher Details":
    st.markdown('<div class="sec-head"><span>🏫</span> Teacher Details</div>', unsafe_allow_html=True)
    st.markdown('<div class="glass-card">', unsafe_allow_html=True)
    emp_id = st.text_input("Enter Employee ID", placeholder="e.g. TCH-001")
    search = st.button("🔍  Search")
    st.markdown('</div>', unsafe_allow_html=True)

    if search:
        found = None
        for t in data["teachers"]:
            if t["emp_id"] == emp_id:
                found = t; break
        if not found:
            st.markdown('<div class="toast-err">⚠️ No teacher found with this Employee ID.</div>', unsafe_allow_html=True)
        else:
            st.markdown(f"""
            <div class="result-card">
                <div class="name">👩‍🏫 {found['name']}</div>
                <div class="row"><span class="key">Employee ID</span><span>{found['emp_id']}</span></div>
                <div class="row"><span class="key">Age</span><span>{found['age']}</span></div>
                <div class="row"><span class="key">Email</span><span>{found['email']}</span></div>
                <div class="row"><span class="key">Subject</span><span style="color:#60a5fa; font-weight:600;">{found['subject']}</span></div>
            </div>
            """, unsafe_allow_html=True)

# ══════════════════════════════════════════════════════════════════════════════
# ALL RECORDS
# ══════════════════════════════════════════════════════════════════════════════
elif page == "All Records":
    tab1, tab2 = st.tabs(["🎒  Students", "👩‍🏫  Teachers"])

    with tab1:
        st.markdown('<div class="sec-head"><span>🎒</span> All Students</div>', unsafe_allow_html=True)
        if data["students"]:
            rows = ""
            for s in data["students"]:
                g = s.get("grades", {})
                avg = f"{sum(g.values())/len(g):.1f}" if g else "—"
                rows += f'<tr><td>{s["name"]}</td><td><span class="pill pill-purple">{s["roll_no"]}</span></td><td>{s["age"]}</td><td>{s["email"]}</td><td style="color:#a78bfa; font-weight:600;">{avg}</td></tr>'
            st.markdown(f'<div class="glass-card"><table class="tbl"><thead><tr><th>Name</th><th>Roll No</th><th>Age</th><th>Email</th><th>Avg Score</th></tr></thead><tbody>{rows}</tbody></table></div>', unsafe_allow_html=True)
        else:
            st.markdown('<div class="glass-card" style="color:rgba(255,255,255,0.4); text-align:center; padding:2rem;">No students registered yet.</div>', unsafe_allow_html=True)

    with tab2:
        st.markdown('<div class="sec-head"><span>👩‍🏫</span> All Teachers</div>', unsafe_allow_html=True)
        if data["teachers"]:
            rows = ""
            for t in data["teachers"]:
                rows += f'<tr><td>{t["name"]}</td><td><span class="pill">{t["emp_id"]}</span></td><td>{t["age"]}</td><td>{t["email"]}</td><td style="color:#60a5fa;">{t["subject"]}</td></tr>'
            st.markdown(f'<div class="glass-card"><table class="tbl"><thead><tr><th>Name</th><th>Emp ID</th><th>Age</th><th>Email</th><th>Subject</th></tr></thead><tbody>{rows}</tbody></table></div>', unsafe_allow_html=True)
        else:
            st.markdown('<div class="glass-card" style="color:rgba(255,255,255,0.4); text-align:center; padding:2rem;">No teachers registered yet.</div>', unsafe_allow_html=True)
