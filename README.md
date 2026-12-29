# vishal-ai-studio

import streamlit as st
import json
import math
from datetime import datetime

st.set_page_config(
    page_title="Vishal AI Studio",
    page_icon="🎬",
    layout="wide"
)

st.title("🎬 VISHAL AI STUDIO")
st.caption("Your Personal Multi-Agent Video Production Dashboard")

st.success("Cloud Dashboard is running")

st.subheader("🎥 Create New Project")

command = st.text_area(
    "Give your AI Director a command",
    placeholder="Create a cinematic 3D story about space exploration..."
)

col1, col2 = st.columns(2)

with col1:
    video_type = st.selectbox(
        "Video Style",
        ["Realistic", "2D Animation", "3D Animation",
         "Cinematic", "Documentary", "Mixed"]
    )

    language = st.selectbox(
        "Language",
        ["Hindi", "English", "Hinglish", "Other"]
    )

with col2:
    duration = st.selectbox(
        "Video Duration",
        ["1 minute", "5 minutes", "10 minutes",
         "15 minutes", "30 minutes"]
    )

    quality = st.selectbox(
        "Output Quality",
        ["720p", "1080p", "4K"]
    )

aspect = st.selectbox(
    "Aspect Ratio",
    ["16:9 YouTube", "9:16 Shorts/Reels", "1:1 Square"]
)

if st.button("🚀 Generate Production Plan", type="primary"):
    if not command.strip():
        st.warning("Please enter your video command.")
    else:
        minutes = int(duration.split()[0])
        scene_count = math.ceil(minutes * 60 / 8)

        project = {
            "studio": "Vishal AI Studio",
            "created": datetime.now().isoformat(),
            "command": command,
            "style": video_type,
            "language": language,
            "duration": duration,
            "quality": quality,
            "aspect_ratio": aspect,
            "planned_scenes": scene_count,
            "agents": [
                "Master Director",
                "Research Agent",
                "Script Agent",
                "Storyboard Agent",
                "Image Agent",
                "3D Agent",
                "Video Agent",
                "Voice Agent",
                "Music Agent",
                "Editing Agent",
                "Quality Agent"
            ],
            "status": "Planning Created"
        }

        st.session_state["project"] = project

        st.success("Production plan created!")

if "project" in st.session_state:
    p = st.session_state["project"]

    st.divider()
    st.subheader("📋 Project Overview")

    a, b, c = st.columns(3)
    a.metric("Planned Scenes", p["planned_scenes"])
    b.metric("Duration", p["duration"])
    c.metric("Resolution", p["quality"])

    st.subheader("🤖 AI Agent Team")

    for agent in p["agents"]:
        st.write("🟡 " + agent + " — Awaiting Connection")

    st.info(
        "This is a planning prototype. "
        "AI generation and rendering APIs are not connected yet."
    )

    st.download_button(
        "📥 Download Project JSON",
        data=json.dumps(p, indent=2),
        file_name="vishal_ai_project.json",
        mime="application/json"
    )

st.divider()
st.caption("Vishal AI Studio | Version 1.0 | Cloud Dashboard")
