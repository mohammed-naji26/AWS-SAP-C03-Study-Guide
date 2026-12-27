# Upload the Study Guide to GitHub Manually

## Prepare the folder

1. Extract the downloaded ZIP. Open the extracted `AWS-SAP-C03-Study-Guide` folder.
2. Confirm you see `README.md` and folders `01-foundations` through `17-reference`.
3. Create the repository at [GitHub New Repository](https://github.com/new). Suggested name: `AWS-SAP-C03-Study-Guide`. Select Public if you want anyone to read it. Do not initialize with a conflicting README or license if uploading the existing folder.

## Option A: GitHub Desktop (reliable for nested folders)

1. Install [GitHub Desktop](https://desktop.github.com/) if needed and sign in.
2. Clone the new repository (or create a local repository in the extracted folder and publish it).
3. Copy all **contents** of the extracted folder into the cloned repository root, including `README.md` and the numbered folders. Do not copy the outer ZIP itself.
4. Review changes and commit with a message such as `Add SAP-C03 service cheat sheets`. Push origin.
5. Open your repository on GitHub. The root README should display section links; open one to verify it resolves.

## Option B: Git command line

From the extracted folder after creating an empty repository:

```bash
git init -b main
git add .
git commit -m "Add SAP-C03 service cheat sheets"
git remote add origin https://github.com/mohammed-naji26/AWS-SAP-C03-Study-Guide.git
git push -u origin main
```

Authenticate using supported GitHub mechanisms when prompted. Never include access tokens in a file or command history. If the remote repository already contains commits, clone it first and copy the folder contents rather than force-pushing.

## Option C: GitHub website

On your repository click **Add file → Upload files** (or the upload link in an empty repository). Extract the ZIP first. Where your browser supports dragging folders, drag the contents of the extracted folder into the upload area. If the browser flattens directories or refuses folder upload, use GitHub Desktop or Git CLI instead. Review the paths and commit.

## Final check

- The repository root contains README.md, not another nested repository folder.
- Chapter links open .md documents and Mermaid diagrams display in GitHub.
- The public visibility setting is deliberate. No original third-party screenshots/images are included.
