# ECE 284 Final Project

**PLEASE CLONE THIS REPOSITORY WITH `git clone https://github.com/colinm22283/ECE284_Team_Group_2_2.git --recursive`. WE USE SUBMODULES TO GET AROUND GITHUBS FILESIZE LIMITS**

## Folder layout

```
ECE284_Team_<Teamname>/
├── Part1_Vanilla/
│   ├── software/            VGG16 quantization-aware training
│   └── hardware/            RTL core, testbench and verification
│       ├── verilog/         design files + core_tb.v
│       └── sim/             filelist, activation.txt, weight_kij0-8.txt, psum.txt
├── Part2_Diff_Processing/   Differential video-frame processing
│   ├── verilog/             design files + core_tb.v
│   └── sim/                 filelist, stimulus and expected-output files
├── Part3_Alphas/            +alpha
│   ├── alpha1/
│   │   └── hardware/        Our Baugh-Wooley Multiplier and tests.
│   └── alpha2/
│       └── synth/           Our SKY130 synthesis.
└── Part4_docs/              Report, poster, progress report, FPGA report
```

## Submission

You submit by pushing a git tag to your team's GitHub repository. TAs grade the commit that the tag points to. The course staff must be able to open your repository; see the assignment page for how to give them access.

| Submission | Tag | Deadline | What it is for |
|------------|-----|----------|----------------|
| Initial | `initial` | None | Proof of progress: your project as it was on the day of your poster presentation (passing functionality, alpha implementation and so on). |
| Final | `final` | **December 12, 2026, 11:59 PM** (Pacific time) | Grading. Anything added after your poster session, including new alphas, must be explicitly mentioned in the report. |

To create and push a tag, commit all your files first, then run:

```
git tag final
git push origin final
```

- A tag counts only once it is on GitHub. `git tag` on its own creates it only on your computer, so check that it appears under **Tags** on your repository's GitHub page.
- The `initial` tag must point to a commit from the day of your poster presentation. If you create it later, give it that commit's hash: `git tag initial <commit-hash>`.
- The time the `final` tag reaches GitHub is your submission time. Pushing it after the deadline, including moving or re-pushing it, gets the same late penalty as the homeworks.
- To change your final submission before the deadline, move the tag to your latest commit:
  ```
  git tag -f final
  git push -f origin final
  ```
