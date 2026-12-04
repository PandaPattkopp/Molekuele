# Molekülzeichner V32

Touch-freundlicher Molekülzeichner mit 2D-/3D-Darstellung, Molekülorbitalen sowie sp-, sp²- und sp³-Hybridorbitalen.

## Start

`index.html` in Safari oder einem modernen Browser öffnen. Für GitHub Pages kann der Repository-Stammordner veröffentlicht werden.

## Performance

- Rendering wird über `requestAnimationFrame` gebündelt.
- Molekülmittelpunkt wird pro Frame nur einmal berechnet.
- Während Drehung, Zoom und Verschiebung werden aufwendige Orbitalüberlagerungen pausiert.
- Bindungsdarstellung und AO-Abtastung verwenden reduzierte, adaptive Detailstufen.
- Formel und molare Masse werden nur nach Strukturänderungen neu berechnet.

## Ladebildschirm

Der Ladebildschirm wird nur angezeigt, wenn JavaScript tatsächlich ausgeführt wird. Ein unabhängiger Failsafe entfernt ihn nach vier Sekunden. Dadurch kann eine Dateivorschau mit blockiertem JavaScript nicht mehr dauerhaft bei 0 % hängen bleiben.
