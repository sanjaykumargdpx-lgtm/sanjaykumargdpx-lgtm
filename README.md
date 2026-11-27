<div align="center"><img src="hero.svg?v=1" alt="Sanjay Kumar — AI-Enhanced Creative Professional" width="100%"></div>
<div align="center"><img src="about-life.svg?v=1" alt="About Sanjay and creative capabilities" width="100%"></div>
<div align="center"><img src="stack.svg?v=1" alt="Creative technology stack" width="100%"></div>
<div align="center"><img src="id-dashboard.svg?v=1" alt="Creative identity dashboard" width="100%"></div>

## Selected work
> Add links to actual public projects below. Your CV describes client and company work but does not provide public repository URLs.

| Project area | Add your public case study or repository |
|---|---|
| Brand identity & visual systems | `[Project link](#)` |
| Real estate marketing creatives | `[Project link](#)` |
| Motion graphics & video | `[Showreel link](#)` |
| AI-assisted creative workflows | `[Workflow link](#)` |

## Daily 3D contribution city
Add this as `.github/workflows/profile-3d.yml`. It uses [yoshi389111/github-profile-3d-contrib](https://github.com/yoshi389111/github-profile-3d-contrib) to generate contribution SVGs on a daily schedule.

```yaml
name: GitHub Profile 3D Contribution
on:
  schedule:
    - cron: "17 0 * * *"
  workflow_dispatch:
  push:
    branches: [main]
jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v4
      - uses: yoshi389111/github-profile-3d-contrib@latest
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          USERNAME: YOUR_GITHUB_USERNAME
      - name: Commit generated profile
        run: |
          git config user.name github-actions[bot]
          git config user.email 41898282+github-actions[bot]@users.noreply.github.com
          git add -A
          git diff --cached --quiet || git commit -m "Update 3D contribution profile"
          git push
```

After the workflow creates the night-view SVG, add the actual generated path (check the action output first):
```html
<img src="profile-3d-contrib/profile-night-view.svg?v=1" alt="3D contribution city at night" width="100%">
```

<div align="center"><img src="connect.svg?v=1" alt="Connect with Sanjay Kumar" width="100%"></div>

---
**Sanjay Kumar** · AI-Enhanced Creative Professional & Brand Communication Specialist  
New Delhi, India · [Email](mailto:skkoli25183@gmail.com) · [LinkedIn](https://linkedin.com/in/sanjay-kumar-9774a6116)
