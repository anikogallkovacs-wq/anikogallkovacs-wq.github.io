---
title: ''
date: 2024-11-24
type: landing

sections:
  - block: ag-hero
    id: bemutatkozas
    content:
      name: Gáll Anikó
      role: Munkahelyi jóllét kutató | HR szakértő
      tagline: 'Abban segítek, hogy a hétfő reggeli ébredés gondolata ugyanolyan jó érzéssel töltsön el, mint a péntek esti pihenésé.'
      text: |-
        Több mint 10 éve dolgozom a HR és a szervezetfejlesztés területén, jelenleg egy technológiai vállalatnál felelek a HR és a jóllét területéért. Doktori kutatásomban azt vizsgálom, mitől lesznek a munkahelyi jólléti gyakorlatok valóban eredményesek.
      image: images/aniko-portre.jpg
      buttons:
        - text: Bővebben rólam
          url: about/
        - text: Tudástár
          url: blog/
          secondary: true

  - block: ag-focus
    id: fokusz
    content:
      title: Amivel foglalkozom
      items:
        - icon: heart
          title: Munkahelyi jóllét és mentálhigiéné
          text: Hogyan válhat a jóllét a mindennapi működés részévé, és ne csak egy-egy alkalmi program legyen? Kutatásalapú szemlélet, gyakorlati lépésekkel.
        - icon: users
          title: Szervezeti kultúra
          text: A jóllét ott működik, ahol a kultúra és a vezetés is támogatja. Abban segítek, hogy lássuk, mi erősíti és mi akadályozza ezt egy szervezetben.
        - icon: growth
          title: Képességfejlesztés
          text: Vezetői és munkatársi készségek fejlesztése workshopokon és tréningeken – az önismerettől az erősségeken át az együttműködésig.

  - block: ag-research
    id: phd
    content:
      title: PhD kutatás
      image: images/konferencia.jpg
      image_alt: Gáll Anikó előadást tart a jóllét-tudatosság és a jóllét-érzés kapcsolatáról
      image_caption: Előadás a jóllét-tudatosság és a jóllét-érzés kapcsolatáról, 2026
      subtitle: Óbudai Egyetem, Innovációmenedzsment Doktori Iskola
      text: |-
        A doktori kutatásom azt vizsgálja, milyen szerepet játszik a szervezeti kultúra, a vezetői támogatás és a munkavállalói részvétel abban, hogy a munkahelyi jólléti gyakorlatokat mennyire észlelik eredményesnek.
      link:
        text: Bővebben a kutatásról →
        url: phd/
      model:
        title: A kutatás modellje
        aria: 'A kutatási modell: a szervezeti kultúra, a vezetői támogatás és a munkavállalói részvétel kapcsolata a jólléti gyakorlatok észlelt eredményességével'
        factors:
          - Szervezeti kultúra
          - Vezetői támogatás
          - Munkavállalói részvétel
        outcome: A jólléti gyakorlatok észlelt eredményessége
        note: A nyíl a kutatásban vizsgált kapcsolatokat jelöli – ezek a kutatás kérdései, nem igazolt hatások.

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
