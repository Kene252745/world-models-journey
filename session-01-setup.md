\# Session 01 - Environment setup



Date: 2026-05-02

Goal: Working Python + PyTorch environment.



\## Versions

\- Python 3.12.13 (initial attempt with 3.14 failed - PyTorch only supports up to 3.13)

\- PyTorch 2.11.0+cpu

\- torchvision 0.26.0

\- numpy 2.4.4

\- No NVIDIA GPU on this machine; using CPU PyTorch



\## Commands that worked

\- `uv venv --python 3.12`

\- `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`

\- `.venv\\Scripts\\activate`

\- `uv pip install torch torchvision`



\## Verification

Matrix multiply \[\[1,2],\[3,4]] @ \[\[1,2],\[3,4]] = \[\[7,10],\[15,22]]. Correct.



\## Lessons

\- Python 3.14 too new for ML ecosystem; PyTorch wheels only go up to cp313. Use Python 3.12.

\- ExecutionPolicy needs to be set per-user (RemoteSigned), not just per-Process, to persist.

\- The `>>>` prompt means you're inside Python, not PowerShell. `exit()` to leave.

\- Inside Python: only Python code. In PowerShell: only shell commands.

