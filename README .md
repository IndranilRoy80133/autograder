# Code Autograder

A browser-based autograder for programming assignments in **Java, Python, C++, Ruby and Common Lisp**, with separate sign-in for **students** and **instructors**. Built for courses at Southeast Missouri State University.

- **Students** sign in with their @semo.edu email. They write code in the site's editor, run the visible tests as often as they like, and press **Submit**. The instructor receives the submission immediately, with no Canvas upload.
- **The editor records how the code was written:** what was typed, what was pasted from outside, and when the student left the page. That record goes with the submission so instructors can spot copy-pasted work.
- **Instructors** write assignments and tests, including hidden tests that students can't read. They grade a whole class with one click, look at each student's writing record and similarity to classmates, release grades, and export a CSV.

**Live site:** https://indranilroy80133.github.io/autograder/

Accounts and data are kept in a free **Firebase** project, Google's service for sign-in and data storage. Code is run in each person's own browser.

---

## One-time setup, about 15 minutes

You'll need a Google account. The free Spark plan is enough, and no billing information is required.

### 1. Create the Firebase project
1. Go to https://console.firebase.google.com and click **Create a project**.
2. Name it, for example `cs-autograder`. You can turn Google Analytics off.

### 2. Turn on email sign-in
1. In the left menu, open **Build → Authentication** and click **Get started**.
2. On the **Sign-in method** tab, choose **Email/Password**, switch on the first toggle, and click **Save**.
3. On the **Settings** tab, open **Authorized domains** and click **Add domain**. Enter `indranilroy80133.github.io`.

### 3. Create the database
1. Open **Build → Firestore Database** and click **Create database**.
2. Pick a US location and choose **production mode**.
3. Open the **Rules** tab. Replace everything there with the contents of `firestore.rules` from this repository, then click **Publish**.

### 4. Connect the website
1. Click the gear icon and choose **Project settings**. Under **Your apps**, click the web icon `</>`.
2. Register an app called `autograder`. Leave Firebase Hosting unticked.
3. Firebase shows a `firebaseConfig` block. Copy the `apiKey`, `authDomain`, `projectId` and `appId` values into `firebase-config.js` in this repository, then commit.

These values aren't secret, since every visitor's browser needs them. The security rules are what protect the data.

### 5. Create your instructor account
1. Open the site and click **Create account**. Use **iroy@semo.edu** and leave the Student ID blank.
2. Confirm your email from the message Firebase sends. Check your junk folder.
3. Sign in. You'll see the instructor pages.

The owner email appears in **two places**: `adminEmails` in `firebase-config.js`, and `isOwner()` in `firestore.rules`. If you ever change it, change both, then publish the rules again. The same goes for the student email domain (`emailDomain` and `isStudent()`).

---

## Accounts and access

| | Students | Instructors |
|---|---|---|
| Who | Anyone with a confirmed **@semo.edu** email | The owner, plus anyone the owner adds on the **Instructors** page |
| Sees | Published assignments, visible tests, their own drafts and submissions, and their own grade once released | Everything |
| Can change | Their own name, student ID, password, drafts and submissions (only while the assignment is open) | Assignments, tests, reference solutions, grades, the instructor list |

- **Sign-up and sign-in:** sign-up needs email confirmation. **Forgot password?** sends a reset link. Users can change their name, student ID and password on **Account**. **Sign out** is at the top right.
- **Enforcement:** the database's security rules enforce all of the above, not just the website. A student who opens the browser's developer tools still can't read hidden tests, reference solutions, other students' work, or unreleased grades.
- **Adding a colleague or grader:** add their email on the **Instructors** page. They then create an account on the sign-in page with that email. If it isn't an @semo.edu address, they're allowed in only because you added it.
- **Removing a student:** the **Students** page removes their profile. To stop them signing in at all, also disable the account in the Firebase console under **Authentication → Users**.

## For students

1. Create an account with your @semo.edu email, confirm it, and sign in.
2. Open an assignment. **Run** runs your code with your own keyboard input. **Run tests** checks it against the visible tests.
3. Press **Submit**, then press it again to confirm. Your instructor has it right away.
4. You can submit again until the assignment closes. Only your latest submission counts.

Your work in progress saves automatically, so you can continue on another computer.

**What's recorded:**
- characters you type
- anything pasted or dropped in from outside the editor, including the text
- text that appears without typing or pasting
- typing speed
- when you leave the page

Copying and pasting within your own code is allowed and is labelled as such.

## For instructors

### Assignments
- Changes save automatically. Tick **Visible to students** to publish an assignment.
- Each assignment has a **Due** date, which is shown to students and used to mark late work.
- An optional **Stop accepting submissions after** time locks the assignment. The security rules enforce it.
- **Pasting** can be set to *allow and record*, *allow, warn and record*, or *block outside pastes*.
- Each test has keyboard input, expected output, points and a comparison mode, and can be marked **Hidden**. Hidden tests are stored where students can't read them. They run only when you grade.
- Students never see the **Reference solution**. Use it with **Fill expected outputs from the reference** and **Check tests against the reference**.
- **Preview as a student** opens an assignment exactly as students see it. Nothing is saved in preview.
- **Download backup** saves everything, including hidden tests and solutions, to one file. **Restore** loads it back.
- To start with examples, click **Add 5 sample assignments** on an empty site: one each in Java, Python, C++, Ruby and Lisp. Then paste in their reference solutions from the private file you were given.

### Grading
1. Open **Grade** and choose an assignment.
2. Click **Grade all submissions**. Every test, hidden ones included, runs on your computer, and the results are saved. Use **Grade new and changed only** after students resubmit.
3. Click **Release grades to students** when you're ready. Each student then sees their score and which tests passed.

The grade table shows, for each student:
- score and tests passed
- submission time, and how late it was
- number of submissions
- the **writing record** rating (**Low**, **Review** or **High**) with reasons
- characters pasted from outside the editor
- active writing time
- the most similar classmate's code, after comments are removed and variable names are ignored

Click a row to see test output, every paste with its text, and a slider that replays the code being written. A **Not submitted** list shows students who haven't submitted. **Download grades (CSV)** exports everything.

**How to read the writing record.** It's evidence to review, not proof. **High** means at least one of these:
- one paste of 150 or more characters
- 40% or more of the code was pasted in
- 50 or more characters appeared without typing or pasting
- typing faster than any person can (over 2,000 characters a minute)

**Review** flags smaller pastes, typing bursts over 900 characters a minute, very short writing times and frequent tab switching. Talk with the student before drawing conclusions.

## Languages

| Language | How it runs | First-time download |
|---|---|---|
| Python | Real CPython 3.14 (Pyodide) | about 12 MB |
| Ruby | Real CRuby 3.4 (ruby.wasm) | about 30 MB |
| C++ | Real Clang 22 with libc++, C++17 | about 100 MB |
| Java | Built-in teaching interpreter (Liang ch. 1–10) | none |
| Common Lisp | Built-in teaching interpreter | none |

The browser caches these downloads after first use. The first C++ compile in a session takes 30–60 seconds. C++ exceptions (`try`/`catch`) are off. Java doesn't support inheritance, interfaces, generics, ArrayList or exceptions. Lisp doesn't support macros or CLOS.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole site |
| `firebase-config.js` | Your Firebase project settings, owner email and email domain |
| `firestore.rules` | Security rules to paste into the Firebase console. The website doesn't load this file. |
| `README.md` | This file |
| `LICENSE` | MIT License for the code |

## Limits of the free plan

The free Firebase plan allows 50,000 database reads and 20,000 writes a day. That's far more than a course of a few hundred students uses. A student's draft saves at most every 90 seconds while they type.

## Copyright and license

© 2026 Indranil Roy, Southeast Missouri State University.

- **Code:** [MIT License](LICENSE)
- **Sample assignments and documentation:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
- **Third-party libraries** keep their own licenses: Firebase JS SDK (Apache-2.0), Pyodide (MPL-2.0), ruby.wasm (MIT), YoWASP Clang / LLVM (Apache-2.0 with LLVM exception), browser_wasi_shim (MIT or Apache-2.0) and JSZip (MIT or GPLv3).
