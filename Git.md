<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Git, GitHub, and GitHub Actions Interview Questions</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            margin: 20px;
        }
        h1, h2 {
            color: #333;
        }
        span.question {
            color: red;
            font-weight: bold;
        }
        span.answer {
            color: blue;
        }
        pre {
            background: #f4f4f4;
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 5px;
        }
    </style>
</head>
<body>
    <h1>Git, GitHub, and GitHub Actions Interview Questions and Answers</h1>

    <h2>Git</h2>

    <p><span class="question">Q1: What is Git, and why is it used?</span></p>
    <p><span class="answer">A:</span> Git ek distributed version control system hai jo code changes ko track karne aur multiple developers ke beech collaboration ko enable karne ke liye use hota hai.</p>

    <p><span class="question">Q2: How do you initialize a Git repository?</span></p>
    <p><span class="answer">A:</span> <code>git init</code> command ka use karke ek nayi Git repository initialize ki ja sakti hai.</p>

    <p><span class="question">Q3: How do you check the status of your Git repository?</span></p>
    <p><span class="answer">A:</span> <code>git status</code> command ka use karke repository ke current state ko check kiya ja sakta hai.</p>

    <p><span class="question">Q4: How do you stage changes in Git?</span></p>
    <p><span class="answer">A:</span> <code>git add &lt;file&gt;</code> command ka use karke specific file ko stage kiya ja sakta hai. Sabhi files ko stage karne ke liye <code>git add .</code> ka use karein.</p>

    <p><span class="question">Q5: How do you commit changes in Git?</span></p>
    <p><span class="answer">A:</span> <code>git commit -m "Commit message"</code> command ka use karke staged changes ko commit kiya ja sakta hai.</p>

    <!-- Add more questions and answers here -->

    <h2>GitHub Repository</h2>

    <p><span class="question">Q1: What is GitHub, and how is it different from Git?</span></p>
    <p><span class="answer">A:</span> Git ek version control tool hai, jabki GitHub ek hosting service hai jo Git repositories ko store aur manage karne ke liye use hoti hai.</p>

    <p><span class="question">Q2: How do you create a new repository on GitHub?</span></p>
    <p><span class="answer">A:</span>
        <ol>
            <li>GitHub website par login karein.</li>
            <li>"New Repository" button par click karein.</li>
            <li>Repository ka naam aur details fill karein.</li>
            <li>"Create Repository" button par click karein.</li>
        </ol>
    </p>

    <p><span class="question">Q3: How do you clone a GitHub repository?</span></p>
    <p><span class="answer">A:</span> <code>git clone &lt;repository_url&gt;</code> command ka use karke GitHub repository ko clone kiya ja sakta hai.</p>

    <p><span class="question">Q4: How do you create a pull request on GitHub?</span></p>
    <p><span class="answer">A:</span>
        <ol>
            <li>Changes ko apne branch me push karein.</li>
            <li>GitHub par jaake "Pull Requests" tab par click karein.</li>
            <li>"New Pull Request" button par click karein.</li>
            <li>Base aur compare branches ko select karein.</li>
            <li>"Create Pull Request" button par click karein.</li>
        </ol>
    </p>

    <!-- Add more questions and answers here -->

    <h2>GitHub Actions</h2>

    <p><span class="question">Q1: What are GitHub Actions?</span></p>
    <p><span class="answer">A:</span> GitHub Actions ek CI/CD tool hai jo workflows ko automate karne ke liye use hota hai, jaise code build karna, test run karna, aur deployment.</p>

    <p><span class="question">Q2: How do you create a GitHub Actions workflow?</span></p>
    <p><span class="answer">A:</span>
        <ol>
            <li><code>.github/workflows/</code> directory me ek YAML file banayein.</li>
            <li>Workflow ke steps aur jobs define karein.</li>
            <li>File ko commit aur push karein.</li>
        </ol>
    </p>

    <p><span class="question">Q3: What is the syntax of a GitHub Actions workflow file?</span></p>
    <p><span class="answer">A:</span> YAML syntax ka use hota hai. Example:</p>
    <pre>
name: CI Workflow
on:
  push:
    branches:
      - main
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
      - name: Run tests
        run: npm test
    </pre>

    <!-- Add more questions and answers here -->

    <h2>Deep-Dive Use Cases</h2>

    <p><span class="question">Q1: How do you resolve a merge conflict in Git?</span></p>
    <p><span class="answer">A:</span> Merge conflicts ko resolve karne ke liye:
        <ol>
            <li>Conflicted file ko open karein aur conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) ko identify karein.</li>
            <li>Changes ko manually merge karein.</li>
            <li>File ko save karein aur `git add <file>` command ka use karein.</li>
            <li>`git commit` command run karein to finalize the merge.</li>
        </ol>
    </p>

    <p><span class="question">Q2: How do you revert a specific commit in Git?</span></p>
    <p><span class="answer">A:</span> `git revert <commit_hash>` command ka use karke specific commit ko undo kiya ja sakta hai bina history ko overwrite kiye.</p>

    <p><span class="question">Q3: How do you squash multiple commits into one?</span></p>
    <p><span class="answer">A:</span> Interactive rebase ka use karein:
        <ol>
            <li>`git rebase -i HEAD~n` command run karein (n = number of commits to squash).</li>
            <li>"pick" ko "squash" ya "s" me change karein for subsequent commits.</li>
            <li>Commit message ko edit karein aur rebase complete karein.</li>
        </ol>
    </p>

    <p><span class="question">Q4: How do you create and apply a patch in Git?</span></p>
    <p><span class="answer">A:</span>
        <ol>
            <li>Patch banane ke liye: `git diff > patchfile.patch`.</li>
            <li>Patch apply karne ke liye: `git apply patchfile.patch`.</li>
        </ol>
    </p>

    <p><span class="question">Q5: How do you handle large files in Git repositories?</span></p>
    <p><span class="answer">A:</span> Git LFS (Large File Storage) ka use karein:
        <ol>
            <li>`git lfs install` command run karein.</li>
            <li>`git lfs track "*.filetype"` command ka use karein.</li>
            <li>Changes ko commit aur push karein.</li>
        </ol>
    </p>

    <p><span class="question">Q6: How do you automate code reviews using GitHub Actions?</span></p>
    <p><span class="answer">A:</span> GitHub Actions workflow me linter ya static analysis tools integrate karein. Example:
        <pre>
name: Code Review
on:
  pull_request:
    branches:
      - main
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
      - name: Run linter
        run: npm run lint
        </pre>
    </p>

    <p><span class="question">Q7: How do you deploy a static website using GitHub Pages?</span></p>
    <p><span class="answer">A:</span>
        <ol>
            <li>Repository settings me "Pages" section par jaayein.</li>
            <li>Branch aur folder select karein (e.g., `main` branch, `/docs` folder).</li>
            <li>Save karein aur GitHub Pages URL par website access karein.</li>
        </ol>
    </p>

    <p><span class="question">Q8: How do you secure secrets in GitHub Actions workflows?</span></p>
    <p><span class="answer">A:</span> Secrets ko repository settings me "Secrets and variables" section me add karein. Workflow me `${{ secrets.SECRET_NAME }}` syntax ka use karein.</p>

    <p><span class="question">Q9: How do you handle monorepos with GitHub Actions?</span></p>
    <p><span class="answer">A:</span> Paths filter karne ke liye `paths` aur `paths-ignore` ka use karein. Example:
        <pre>
on:
  push:
    paths:
      - "service-a/**"
      - "shared-libs/**"
        </pre>
    </p>

    <p><span class="question">Q10: How do you rollback a deployment using GitHub Actions?</span></p>
    <p><span class="answer">A:</span> Rollback script ko workflow me define karein aur manual trigger (`workflow_dispatch`) ka use karein.</p>

    <!-- Add 40 more deep-dive use-case questions here -->
</body>
</html>