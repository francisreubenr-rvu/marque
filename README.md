<p align="center">
  <a href="https://francisreubenr-rvu.github.io/marque/"><img src="docs/images/banner.webp" alt="Marque. Pick the SGPA you want and see what each exam still has to give you. An example shows the marks needed in five finals for an 8.50." width="100%"></a>
</p>

Marque is an SGPA calculator for RV University B.Tech students. Type your marks and it works out your grades. Type the SGPA you want and it works backwards to the marks you still need.

**[Open Marque](https://francisreubenr-rvu.github.io/marque/)**

![Eight semesters shown as planets around the sun](docs/images/semesters.webp)

## What it does

- **Works out your SGPA as you type,** using RVU's grading scale and course credits.
- **Works backwards.** Give it a target and it spreads the marks you need over the assessments you have left. Courses you call easy are asked for more.
- **Warns you early** when a CIE falls below its pass mark, or when 28 out of 70 is out of reach.
- **Knows your courses.** Semesters 1 to 3 come filled in, with a switch for a minor. Later semesters start empty.
- **Moves your marks around:** read them from an RVU marks PDF, export or import CSV, or copy a share link.
- **Keeps them on your device.** Everything is saved in your browser, and there is no server.

| Enter your marks | Work backwards |
|---|---|
| ![Mark entry table with example marks](docs/images/marks.webp) | ![Reverse calculator with a target SGPA](docs/images/reverse.webp) |

The marks in these pictures are made up.

## How the numbers work

Each course is out of 100: CIE 1 (20), CIE 2 (25), CIE 3 (25) and the final, SEE (30).

| Total | 90+ | 80+ | 70+ | 60+ | 50+ | 45+ | 40+ | Below 40 |
|---|---|---|---|---|---|---|---|---|
| **Grade** | O | A+ | A | B+ | B | C | P | F |
| **Points** | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 0 |

SGPA is the sum of credits times points, divided by the sum of credits. The PDF reader checks a file's type, size and contents before it opens it.

## Run it

You need Node.js.

```bash
git clone https://github.com/francisreubenr-rvu/marque.git
cd marque
npm install
npm run dev
```

`npm run check:sem3` tests the Semester 3 credits and the way saved marks carry over between versions. `npm run deploy` runs that check, builds the site and publishes it to GitHub Pages.

## Files

```text
src/App.jsx           tabs and semester selection
src/components/       planets, mark table, dashboard, reverse calculator
src/utils/            grade maths, course lists, storage, PDF reading
scripts/              the Semester 3 check
docs/                 full specification and pictures
archive/              the first single-file version, no longer used
```

Built with React, Vite, Tailwind CSS, Framer Motion and Three.js.

Marque is a student project and isn't run by RV University. Your official results are the ones that count.
