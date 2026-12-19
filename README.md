# SmartWatch Console

Console web (Web Bluetooth) para configurar o SmartWatch: provisiona Wi-Fi (serviço BLE `0xFF00`,
características `0xFF01`–`0xFF03`), lista e remove redes salvas (`0xFF04`) e mostra o tráfego BLE.

- Arquivo único: `index.html`. Sem build.
- Funciona em Chrome/Edge (PC e Android). No iPhone, Safari e Chrome não têm Web Bluetooth: use o app Bluefy (a página detecta o iOS e mostra o link).
- Web Bluetooth exige HTTPS ou `http://localhost`.

O firmware fica em um repositório privado separado; este repositório contém só a página.
