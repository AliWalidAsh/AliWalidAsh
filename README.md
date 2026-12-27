<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a8a,100:3b82f6&height=210&section=header&text=Ali%20Walid%20Ahmad&fontColor=ffffff&fontSize=54&fontAlignY=36&desc=C%2B%2B%20%C2%B7%20Databases%20%C2%B7%20Project%20management&descSize=18&descAlignY=58" width="100%" alt="Ali Walid Ahmad"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2600&pause=900&color=60A5FA&center=true&vCenter=true&width=720&height=45&lines=Information+systems+student+at+AUC;Built+a+database+engine+and+a+two+player+game+in+C%2B%2B;Project+manager+of+a+four+person+app+team;Former+computer+science+and+physics+TA" alt="typing"/>

<br/>

<img src="https://img.shields.io/badge/C%2B%2B17-00599C?style=for-the-badge&logo=cplusplus&logoColor=white"/>
<img src="https://img.shields.io/badge/Qt_6-41CD52?style=for-the-badge&logo=qt&logoColor=white"/>
<img src="https://img.shields.io/badge/SQL_Server-A91D22?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>

</div>

---

### About

I study Management of Communication and Information Technology at AUC, after a year in electronics and communications engineering. I like the layer under the app: indexes, hash tables, engines. I have also managed a team building a medical app and taught A Level computer science and O Level physics. I am looking for an internship.

```cpp
struct Ali {
    std::string based = "Cairo, Egypt";
    std::string study = "MICT at The American University in Cairo";
    std::vector<std::string> builtWith = {"C++", "Qt", "SQL", "Python"};

    bool openToInternships() const { return true; }
};
```

---

## Featured work

### Urchin

A quantitative research platform for futures markets, in Rust, TypeScript and Python. It backtests strategies and replays the market on tick data, and an AI model can use the same tools as a person through MCP. AI coding agents write the code. I set the requirements, make the design decisions and oversee their work.

```mermaid
flowchart LR
    U[Web app] --> B[Command bus]
    M[AI model over MCP] --> B
    B --> E[Engine]
    B --> P[Python plugins]
    E --> L[(Tick data)]
```

<sub>Private repository.</sub>

### Mini database

An in memory database in C++ with its own query language. Team of two. I wrote the index interface, the self balancing AVL tree, the query planner and the benchmark.

```mermaid
flowchart LR
    S[Shell] --> P[Command parser] --> D[Database and query planner]
    D --> R[(Record store)]
    D --> I{Index interface}
    I --> H[Hash index]
    I --> A[AVL tree index]
    D --> O[Result printer]
```

```text
FIND type1 = fire AND speed > 90
CREATE INDEX AVL speed
SORT speed DESC LIMIT 10
BENCH SORT speed ASC
```

| Query | Index used | Faster than a full scan |
|:--|:--|--:|
| `FIND name = pikachu` | Hash | about 200x |
| `RANGE speed 100 105` | AVL tree | about 35x |
| `SORT speed ASC` | AVL tree | over 500x |

<sub>493 records, measured on a laptop without compiler optimization. <a href="https://github.com/AliWalidAsh/mini-database">Source code</a></sub>

### Ruins of the Unown

A two player co-op pixel puzzle adventure in C++17 and Qt 6, with five levels and nine puzzle types. Team of four. I built the player, level and puzzle base classes, the clue system, a patrol hazard and all of Level 4, shown below.

<table>
<tr>
<td width="50%"><img src="https://raw.githubusercontent.com/katerikarin/FC2-project/main/docs/screenshots/11_l4_mirrors.png" alt="Mirror hall"/><br/><sub>Mirror hall: bend a beam of light against a timer</sub></td>
<td width="50%"><img src="https://raw.githubusercontent.com/katerikarin/FC2-project/main/docs/screenshots/12_l4_dark.png" alt="Dark floor"/><br/><sub>Dark floor: cross it without seeing the path</sub></td>
</tr>
<tr>
<td width="50%"><img src="https://raw.githubusercontent.com/katerikarin/FC2-project/main/docs/screenshots/13_l4_dials.png" alt="Letter dials"/><br/><sub>Linked letter dials</sub></td>
<td width="50%"><img src="https://raw.githubusercontent.com/katerikarin/FC2-project/main/docs/screenshots/14_l4_boulders.png" alt="Boulders"/><br/><sub>Boulder room</sub></td>
</tr>
</table>

<sub><a href="https://github.com/katerikarin/FC2-project">Source code</a>. A non-commercial student fan project.</sub>

### Arabizi autocorrect

A spell checker for Egyptian Arabic typed in Latin letters and numbers, which has no official spelling. Team of two. I wrote the hash table from scratch (open addressing, tombstones, resizing) and the dictionary and spell checking on top of it.

| You type | It recognises |
|:--|:--|
| `3ayz` | `3ayez` |
| `choukran` | `shokran` |
| `khalas` | `5alas` |
| `kteeeer` | `ktir` |

<sub><a href="https://github.com/AliWalidAsh/arabizi-autocorrect">Source code</a></sub>

---

## More

<table>
<tr>
<td width="33%" valign="top">

**Is3ifny** (not launched)<br/>
Co-founder and project manager. An app for paid consultations with doctors by chat, voice or video. I led a team of four to a testing build.

</td>
<td width="33%" valign="top">

**Restaurant management database**<br/>
Course project on SQL Server. I wrote 16 queries and built the Access front end.

</td>
<td width="33%" valign="top">

**Paint app**<br/>
Added copy, cut, paste and zoom to a team drawing app in C++ and Qt.

</td>
</tr>
</table>

---

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,qt,py,git,github,vscode&theme=dark" alt="tools"/>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:3b82f6,50:1e3a8a,100:0f172a&height=100&section=footer" width="100%" alt="footer"/>
