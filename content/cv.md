---
title: 'CV'
date: 2026-09-06
type: landing

design:
  spacing: '5rem'

# Note: `username` refers to the user's folder name in `content/authors/`

# Page sections
sections:
  - block: resume-experience
    content:
      username: me
    design:
      # Hugo date format
      date_format: 'January 2006'
      # Education or Experience section first?
      is_education_first: false
  - block: markdown
    content:
      title: Relevant Coursework
      text: |
        <div class="text-base text-gray-600 dark:text-gray-300">
        Big Data Technologies<br>
        Data Preparation and Analysis<br>
        Bayesian Computational Statistics<br>
        Statistical Learning<br>
        Linear Regression
        </div>
    design:
      columns: '1'
  - block: markdown
    content:
      title: Technology Stack
      text: |
        <div style="display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:16px;margin-top:24px;">
          <div style="display:flex;flex-direction:column;align-items:center;justify-content:center;gap:12px;min-height:132px;padding:12px 8px;border:1px solid rgba(127,127,127,.25);border-radius:8px;">
            <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" alt="Python logo" width="56" height="56" loading="lazy">
            <span>Python</span>
          </div>
          <div style="display:flex;flex-direction:column;align-items:center;justify-content:center;gap:12px;min-height:132px;padding:12px 8px;border:1px solid rgba(127,127,127,.25);border-radius:8px;">
            <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/numpy/numpy-original.svg" alt="NumPy logo" width="56" height="56" loading="lazy">
            <span>NumPy</span>
          </div>
          <div style="display:flex;flex-direction:column;align-items:center;justify-content:center;gap:12px;min-height:132px;padding:12px 8px;border:1px solid rgba(127,127,127,.25);border-radius:8px;">
            <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/pandas/pandas-original.svg" alt="pandas logo" width="56" height="56" loading="lazy">
            <span>pandas</span>
          </div>
          <div style="display:flex;flex-direction:column;align-items:center;justify-content:center;gap:12px;min-height:132px;padding:12px 8px;border:1px solid rgba(127,127,127,.25);border-radius:8px;">
            <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/pytorch/pytorch-original.svg" alt="PyTorch logo" width="56" height="56" loading="lazy">
            <span>PyTorch</span>
          </div>
          <div style="display:flex;flex-direction:column;align-items:center;justify-content:center;gap:12px;min-height:132px;padding:12px 8px;border:1px solid rgba(127,127,127,.25);border-radius:8px;">
            <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/scikitlearn/scikitlearn-original.svg" alt="scikit-learn logo" width="56" height="56" loading="lazy">
            <span>scikit-learn</span>
          </div>
        </div>
    design:
      columns: '1'
  - block: resume-skills
    content:
      title: Skills & Hobbies
      username: me
  - block: resume-awards
    content:
      title: Awards
      username: me
  - block: resume-languages
    content:
      title: Languages
      username: me
---
