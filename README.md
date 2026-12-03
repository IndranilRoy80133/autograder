# Code Autograder

A browser-based autograder for programming assignments in **Java, Python, C++, Ruby and Common Lisp**. It was built for courses at Southeast Missouri State University.

Students write their code in the site's editor and run the tests as often as they like. When they're done, they download a **submission file** and upload it to Canvas. The editor records how the code was written: what was typed, what was pasted from outside, and when the student left the page. That record goes into the submission so the instructor can spot copy-pasted work.

The instructor writes assignments and tests in the browser, publishes them by uploading one file, and grades a whole class at once by dropping in the Canvas download.

**Live site:** https://indranilroy80133.github.io/autograder/

## For students

1. Open the site and choose an assignment.
2. Write your code in the editor. **Run** runs it with your own keyboard input. **Run tests** checks it against the tests and shows your score.
3. When you're finished, click **Submit…** and enter your name and student ID. A file named like `S123456_java-digit-sum.json` downloads.
4. Upload that file to the matching Canvas assignment.

Your code and writing record are saved in your own browser as you work. They aren't sent anywhere until you upload the file yourself.

**What's recorded:** the number of characters you type, anything pasted or dropped in from outside the editor (including the pasted text), text that appears without typing or pasting, typing speed, and when you leave the page. Copying and pasting within your own code is allowed and is labelled as such.

## For the instructor

### Writing assignments

Open the **Instructor** tab. Each assignment has:

| Field | Purpose |
|---|---|
| Title, ID, language, due date | Shown to students. The ID is used in submission file names. |
| Pasting | **Allow and record**, **Allow, warn and record**, or **Block outside pastes** |
| Time limit per test | Default 5 seconds. Infinite loops are stopped. |
| Instructions | Plain text. A blank line starts a new paragraph, lines indented 4 spaces show as example output, plus `` `code` `` and `**bold**`. |
| Starter code | What students see first |
| Reference solution | Stays in your browser and is never published. **Fill expected outputs from the reference** writes the expected output of every test. **Check tests against the reference** confirms your solution passes. |
| Tests | Keyboard input, expected output, points, how output is compared, and whether the test is hidden |

Output can be compared in six ways:
- ignore trailing spaces (the default)
- exact
- ignore all spacing
- ignore case
- output contains the expected text
- numbers match within ±0.0001

Use **Try it as a student →** to test an assignment exactly as students will see it.

### Publishing assignments

1. In the Instructor tab, click **Download assignments.json**.
2. Upload `assignments.json` to this repository, replacing the old one.
3. Students see the new list within a few minutes. Ask them to reload the page.

Reference solutions are never written into `assignments.json`.

> **Hidden tests are hidden in the student view only.** Because everything runs in the browser, a determined student could read `assignments.json` and see hidden tests' inputs. Use hidden tests to discourage hard-coding answers, not as a secret.

Your drafts are saved in your browser's storage. Use **Download assignments.json** as your backup, and **Import a file** to restore it on another computer.

### Grading

1. In Canvas, open the assignment and click **Download Submissions** to get a `.zip`.
2. Open **Instructor → Grade submissions** and drop the `.zip` in. You can also drop individual `.json` files, or plain source files (`.java`, `.py`, `.cpp`, `.rb`, `.lisp`).
3. Every submission is **graded again on your computer**. The score inside a student's file is ignored.

The grade table shows, for each student:
- **Score** and tests passed
- **Writing record**: **Low**, **Review** or **High**, with the reasons
- **Pasted**: characters pasted from outside the editor, and how many pastes
- **Active time**: time actually spent writing
- **Most similar**: the classmate whose code is closest, after comments are removed and variable names are ignored. 80% or more is shown in red.
- **File edited**: the submission file was changed by hand after it was made

Click a row to see:
- each test's expected and actual output
- every paste, with the pasted text
- a **replay slider** that steps through snapshots of the code as it was written

**Download grades (CSV)** exports all columns for Canvas or Excel.

**How to read the writing record.** It's evidence to review, not proof. **High** means at least one of these:
- one paste of 150 or more characters
- 40% or more of the code was pasted in
- 50 or more characters appeared without typing or pasting
- the student typed faster than a person can (more than 2,000 characters a minute)

**Review** flags smaller pastes, unusually fast typing bursts, very short writing times and frequent tab switching. Students sometimes paste their own work from an earlier draft or from another editor, so talk to the student before drawing conclusions.

**The seal is a deterrent, not a lock.** Each submission carries a SHA-256 seal, and the grader reports **file edited** if the contents were changed afterwards. Because the seal is made in the browser, a skilled student could forge one. Treat it as a deterrent.

## Languages

| Language | How it runs | First-time download |
|---|---|---|
| Python | Real CPython 3.14 (Pyodide) | about 12 MB |
| Ruby | Real CRuby 3.4 (ruby.wasm) | about 30 MB |
| C++ | Real Clang 22 with libc++, C++17 | about 100 MB |
| Java | Built-in teaching interpreter | none |
| Common Lisp | Built-in teaching interpreter | none |

After the first use, the browser caches the downloads.

Limitations:
- **C++**: the first compile in a session takes 30–60 seconds while the compiler starts. After that, each compile takes a few seconds. Exceptions (`try`/`catch`) are turned off.
- **Java**: covers Liang chapters 1–10, which includes primitive types, Strings, Scanner, Math, arrays, methods, classes and objects. It doesn't support inheritance, interfaces, generics, ArrayList or exceptions.
- **Lisp**: covers common introductory Common Lisp, including `defun`, `let`, `cond`, recursion, list functions, `mapcar`/`reduce`, `loop`, `dotimes`/`dolist`, `format`, hash tables, arrays and `read`/`read-line`. It doesn't support macros or CLOS.
- **Python and Ruby**: only the standard library is available.

If a CDN is ever blocked, the runtime addresses are in the `CONFIG` block at the top of the script in `index.html`. They can point to copies hosted elsewhere.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole site: student page, instructor page, grader and runners |
| `assignments.json` | The published assignments students see |
| `README.md` | This file |
| `LICENSE` | MIT License for the code |

## Privacy

Nothing is sent to a server. Student code and writing records stay in the student's browser until the student uploads the submission file to Canvas. Grading happens in the instructor's browser.

## Copyright and license

© 2026 Indranil Roy, Southeast Missouri State University.

- **Code:** [MIT License](LICENSE)
- **Sample assignments and documentation:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
- **Third-party runtimes** keep their own licenses: Pyodide (MPL-2.0), ruby.wasm (MIT), YoWASP Clang / LLVM (Apache-2.0 with LLVM exception), browser_wasi_shim (MIT or Apache-2.0) and JSZip (MIT or GPLv3).
