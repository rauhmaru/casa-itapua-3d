# casa-itapua-3d
Casa de Itapuã em 3D navegável (Three.js)

- `index.html`: o modelo. Precisa ser servido por HTTP (GitHub Pages ou `python3 -m http.server`).
- `casa-itapua-3d.html`: o mesmo modelo em um arquivo único, que abre direto no navegador, sem internet.
- `dados.js`: iluminação global gravada (traçado de raios) e céu HDRI "sky" (CC0, pacote @pmndrs/assets).
- `three.module.js` e `addons/`: Three.js r170.

Controles: arraste para girar, **Caminhar** para andar com WASD ou joystick, toque nas portas para abrir.
