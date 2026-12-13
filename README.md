# Telar

Telar checks how branches interact before a merge. It connects a failing integration test to the changes under review and records the verification run after a repair.

[Explore the example](https://ricardo-lopez-engineering.vercel.app/#telar) · [Application source on GitLab](https://gitlab.com/gitlab-ai-hackathon/transcend-october-2026/38375354/showcase) · [Submission text](DEVPOST.md)

## Follow the investigation

Start with the branch comparison, inspect the failure, then look at the repaired run. The screenshots below are available without signing in or running a pipeline. The [hosted workspace](https://telar-alpha.vercel.app/) depends on a separate service and may remain on the connection screen.

The screenshots show saved public examples in the live application. They use deliberately seeded defects. No new analysis or repair was started to capture these images.

| Image | Description |
| --- | --- |
| [Branch comparison](images/telar-branch-comparison.png) | Passing focused combination and blocked full combination. |
| [Failure investigation](images/telar-failure-investigation.png) | Saved Duo explanation with links to the tested source. |
| [Repair verification](images/telar-repair-verification.png) | Recorded source repair, CI results and paired integration check. |

The application source and CI/CD history remain on GitLab. This repository hosts the images and copy used in the submission.
