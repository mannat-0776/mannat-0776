from pathlib import Path

readme = r'''<div align="center">

<!-- Modern GitHub profile banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:312E81,100:0EA5E9&height=190&section=header&text=MANNAT%20WALIA&fontSize=42&fontColor=FFFFFF&fontAlignY=38&desc=Computer%20Engineering%20Student%20%7C%20Python%20Developer&descAlignY=60&descSize=16" width="100%" alt="Mannat Walia profile banner" />

# Hi, I'm Mannat 👋

### Computer Engineering Student · Python Developer · AI & Automation Learner

Learning by building, exploring ideas, and turning concepts into practical software.

[![GitHub](https://img.shields.io/badge/GitHub-mannat--0776-181717?style=for-the-badge&logo=github)](https://github.com/mannat-0776)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/mannat-walia-dev/)

</div>

<img align="right" height="200" src="https://cdn.dribbble.com/users/1162077/screenshots/3848914/programmer.gif" alt="Programmer animation" />

## 👨‍💻 About Me

I'm a Computer Engineering student interested in software development, AI, automation, and data.

- 🌱 Currently learning and improving my development skills.
- 🐍 Exploring Python, data analysis, and AI-powered applications.
- 🔌 Interested in APIs, automation, and connecting software systems.
- 🧪 Learning through experimentation, practical projects, and continuous improvement.
- 🎯 Focused on building a strong foundation and sharing what I learn.

<br clear="right"/>

## 🛠️ Technologies & Tools

*Technologies I've worked with and am currently learning.*

<div align="center">

### Languages & Web Development

[![My Skills](https://skillicons.dev/icons?i=python,html,css,js,react,ts,nodejs)](https://skillicons.dev)

### Database, Data & Analytics

[![My Skills](https://skillicons.dev/icons?i=mysql,supabase)](https://skillicons.dev)
<br/>
<img src="https://img.shields.io/badge/Power%20BI-Learning-F2C811?style=for-the-badge&logo=powerbi&logoColor=111111" alt="Power BI" />
<img src="https://img.shields.io/badge/NumPy-Learning-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" />
<img src="https://img.shields.io/badge/Pandas-Learning-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas" />

### APIs, Version Control & Creative Tools

[![My Skills](https://skillicons.dev/icons?i=git,github,)](https://skillicons.dev)
<br/>
<img src="https://img.shields.io/badge/AI%20APIs-Exploring-6E56CF?style=for-the-badge" alt="AI APIs" />
<img src="https://img.shields.io/badge/Canva-Learning-00C4CC?style=for-the-badge&logo=canva&logoColor=white" alt="Canva" />

</div>

## 🔭 What I'm Focused On

- Strengthening my Python and web development fundamentals.
- Learning to work with databases, APIs, and AI services.
- Improving my data analysis and visualization skills.
- Building practical projects and documenting my progress.

## 📊 GitHub Stats

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=mannat-0776&show_icons=true&hide_border=true&theme=tokyonight&rank_icon=github" alt="Mannat's GitHub statistics" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=mannat-0776&layout=compact&hide_border=true&theme=tokyonight" alt="Most used languages" />

<img src="https://streak-stats.demolab.com?user=mannat-0776&theme=tokyonight&hide_border=true" height="165" alt="GitHub contribution streak" />

</div>

## 🤝 Let's Connect

I'm always open to connecting with developers, learners, and people building interesting things.

- **GitHub:** [@mannat-0776](https://github.com/mannat-0776)
- **LinkedIn:** [Connect with me](https://www.linkedin.com/in/mannat-walia-dev/)
- **Email:** [maannatwalia05@gmail.com](mailto:maannatwalia05@gmail.com)

<div align="center">

### 💡 Keep learning. Keep building. Keep improving.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:312E81,100:0EA5E9&height=100&section=footer" width="100%" alt="Footer banner" />

</div>
'''
path = Path("/mnt/data/README.md")
path.write_text(readme, encoding="utf-8")
print(f"Created {path} ({path.stat().st_size} bytes)")
