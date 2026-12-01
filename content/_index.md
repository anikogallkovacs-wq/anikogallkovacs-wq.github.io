---
title: ''
date: 2024-11-24
type: landing

sections:
  - block: resume-biography-3
    content:
      username: admin
      headings:
        about: "Szakmai bemutatkozás"
        education: "Tanulmányok és szakmai tapasztalat"
        interests: "Szakterületek"
      text: ''
      button:
        text: ''
        url: ''
    design:
      background:
        gradient_mesh:
          enable: true
      avatar:
        size: medium
        shape: circle
      name:
        size: lg

  - block: markdown
    id: phd
    content:
      title: 'PhD kutatás'
      subtitle: 'Munkahelyi jólléti gyakorlatok a szervezetekben'
      text: |-
        A doktori kutatásom azt vizsgálja, milyen szerepet játszik a szervezeti kultúra, a vezetői támogatás és a munkavállalói részvétel abban, hogy a munkahelyi jólléti gyakorlatokat mennyire észlelik eredményesnek.

        [Bővebben a kutatásról →](phd/)
    design:
      columns: '1'

  - block: collection
    id: posts
    content:
      title: Tudástár
      subtitle: Kutatásalapú írások a munkahelyi jóllétről
      text: ''
      page_type: blog
      count: 3
      filters:
        author: ''
        category: ''
        tag: ''
        exclude_featured: false
        exclude_future: false
        exclude_past: false
      order: desc
    design:
      view: card
      spacing:
        padding: [0, 0, 0, 0]
  - block: markdown
    id: posts-more
    content:
      title: ''
      text: |-
        [Összes írás a Tudástárban →](blog/)
    design:
      columns: '1'
      spacing:
        padding: [0, 0, '3rem', 0]
---
