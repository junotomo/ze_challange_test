


## To run

Defina a variável de ambiente `GOOGLE_MAPS_API_KEY` na hora do build (o Rollup não lê arquivos `.env` sozinho). Os nomes das variáveis estão em `.env.example`.

PowerShell:
```powershell
npm install
$env:GOOGLE_MAPS_API_KEY = "sua-chave"
npm run build
npm start
```

bash:
```bash
npm install
GOOGLE_MAPS_API_KEY="sua-chave" npm run build
npm start
```

A chave vai no JavaScript entregue ao navegador, então qualquer visitante consegue vê-la. No Google Cloud, restrinja-a por domínio (referenciadores HTTP) e apenas às APIs usadas (Maps JavaScript, Places e Geocoding).

Atenção: o botão de localização chama o serviço web de Geocoding, que recusa chaves restritas por referenciador. Com a restrição por domínio, o autocompletar funciona, mas esse botão deixa de preencher o endereço até a chamada ser trocada por `google.maps.Geocoder`.
