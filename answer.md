# Introduction to AI — Final Exam
**Student:** Irakli Tavadze  
**Date:** July 7, 2026

---

## Task 1 — Using generative AI (2 points)

Added a Komodo dragon to the template picture using an AI image-editing tool (Cursor image generation with the original photo as reference).

**Result:**

![](images/komodo-dragon-result.png)

---

## Task 2 — Creating user manual (3 points)

See the step-by-step user manual: [manual/manual.md](manual/manual.md)

---

## Task 3 — Finding the graph (5 points)

The graph was extracted from the chatbot at `graph_bot_Irakli_Tavadze_8365111179744.html` by decrypting the embedded graph definition in the page source.

- **START:** JARO  
- **GOAL:** KARMA  
- **Nodes:** JARO, HALO, EMBER, ALFA, DRAY, HAVEN, MAVEN, WRAIT, ZEST, KARMA

**Directed edges (→):**

| From | To | Weight |
|------|-----|--------|
| JARO | HALO | 1 |
| JARO | EMBER | 1 |
| HALO | ALFA | 1 |
| EMBER | HAVEN | 2 |
| ALFA | MAVEN | 1 |
| HAVEN | ZEST | 1 |
| WRAIT | KARMA | 2 |
| ZEST | KARMA | 1 |
| DRAY | KARMA | 4 |
| ALFA | WRAIT | 2 |

**Undirected edges (↔):**

| A | B | Weight |
|---|---|--------|
| HALO | DRAY | 1 |
| EMBER | DRAY | 1 |
| DRAY | WRAIT | 1 |
| ALFA | DRAY | 1 |

**Full graph diagram:**

![](images/graph.png)

---

## Task 4 — Build a web application (20 points)

The GPA calculator web application is located in the `gpa/` directory.

Open `gpa/index.html` in a browser to use the application.
