---
title: Josh McCamley's Technical Game Designer Portfolio
template: hugo-landing

sections:
  - block: hero
    id: intro
    content:
      title: "Designing gameplay with [Technical Precision]"
      eyebrow: "Technical Game Designer"
      text: "Specializing in mechanics design, UE Blueprints, and system architecture. I bridge the gap between creative vision and technical implementation."
      primary_action:
        text: View Projects
        url: "#projects"
        icon: hero/rocket-launch
      secondary_action:
        text: Contact
        url: "#contact"
    design:
      background:
        gradient:
          start: 'primary-500'
          end: 'transparent'

  - block: portfolio
    id: projects
    content:
      title: Featured Projects
      subtitle: "Selected Game Design & Development Work"
      filters:
        folders:
          - projects
      buttons:
        - name: All
          tag: '*'
        - name: Gameplay
          tag: Gameplay
        - name: Blueprints
          tag: Blueprints
    design:
      columns: 2

  - block: markdown
    id: about
    content:
      title: About Me
      text: |
        I specialize in designing complex game systems that are both engaging and technically robust. Skilled in Unreal Engine Blueprints, C++, and gameplay scripting, I bring ideas to life through code and creative design.
---
