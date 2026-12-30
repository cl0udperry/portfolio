# Jordan Leong · Security engineering

[View the portfolio](https://cl0udperry.github.io/portfolio/) · [Work history](https://cl0udperry.github.io/portfolio/#work) · [Contact](https://cl0udperry.github.io/portfolio/#contact)

I work on enterprise security at ByteDance in Singapore. Before that, I helped application teams at OCBC adopt security testing tools and review releases.

## Projects

| Project | What you can review |
| --- | --- |
| [All Hands](https://cl0udperry.github.io/portfolio/all-hands/) | [Screenshots](https://cl0udperry.github.io/portfolio/all-hands/#closer-heading) and [design notes](https://cl0udperry.github.io/portfolio/all-hands/#built) for a family task list. The screenshots use sample data. The app is an invite-only pilot with a private codebase. |
| [Re:VMP](https://github.com/cl0udperry/revmp) | A local proof of concept that compares Coverity and Black Duck findings across releases. [See the release dashboard](./assets/revmp-releases.png). |
| [Semio](https://github.com/cl0udperry/semio) | A Python tool that normalises findings from four scanners. See how it [generates fix suggestions](https://github.com/cl0udperry/semio/blob/master/backend/app/services/llm_recommender.py) and [applies triage rules](https://github.com/cl0udperry/semio/blob/master/backend/app/services/decision_engine.py). |

## Preview the site

This repository contains the static portfolio and the All Hands project page. GitHub Pages serves the HTML, CSS and assets directly.

From the repository root, run the following with Python 3.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the portfolio](http://127.0.0.1:8000/) or [the All Hands page](http://127.0.0.1:8000/all-hands/). Both pages work without a build step, API keys or a pilot account. The pilot sign-in link opens the separate application.

The All Hands page uses [Figtree under the SIL Open Font License](./all-hands/assets/fonts/figtree-OFL.txt).
