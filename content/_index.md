---
title: ''
date: 2024-11-24
type: landing

sections:
  - block: ag-hero
    id: bemutatkozas
    content:
      layout: full
      name: Gáll Anikó
      role: Munkahelyi jóllét kutató | HR szakértő
      tagline: 'Abban segítek, hogy a hétfő reggeli ébredés gondolata ugyanolyan jó érzéssel töltsön el, mint a péntek esti pihenésé.'
      text: |-
        Doktori kutatásomban azt vizsgálom, mitől lesznek a munkahelyi jólléti gyakorlatok valóban eredményesek – a tudást pedig közérthetően osztom meg.
      image: images/nyito-hid.jpg
      image_alt: Gáll Anikó egy fahídon, nádas előtt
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

  - block: ag-split
    id: rolam-roviden
    content:
      tone: ecru
      image: images/aniko-nevet.jpg
      image_alt: Gáll Anikó nevet
      image_side: right
      eyebrow: Rólam
      title: Emberközpontú szervezetek, kutatásalapon
      text: |-
        Több mint 10 éve dolgozom a HR és a szervezetfejlesztés területén. Mindvégig az foglalkoztatott, hogyan lehet olyan szervezetet építeni, amely jó hely az embereknek, és közben az üzleti célokat is támogatja.
      button:
        text: Bővebben rólam
        url: about/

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
  - block: ag-split
    id: beszelgessunk
    content:
      tone: mint
      image: images/aniko-karba-tett.jpg
      image_alt: Gáll Anikó karba tett kézzel, mosolyogva
      image_side: left
      title: Beszélgessünk!
      text: |-
        Ha kérdésed van a munkahelyi jólléttel kapcsolatban, vagy szeretnél együttműködni, keress bátran!
      button:
        text: Kapcsolat
        url: contact/
---
