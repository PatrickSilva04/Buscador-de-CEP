# Buscador de CEP

Aplicação que, a partir de um CEP digitado, busca o endereço completo e
exibe a localização em um mapa interativo. O preenchimento é automático:
assim que o CEP tem 8 dígitos, a consulta é feita sem precisar clicar em
nenhum botão.

<!-- captura de tela -->

## Funcionalidades

- Busca de endereço pelo CEP usando a API pública do ViaCEP
- Preenchimento automático de rua, bairro, cidade e estado
- Geocodificação do endereço com a API do Nominatim (OpenStreetMap)
- Mapa interativo com marcador no local encontrado (React Leaflet)
- Tratamento de CEP não encontrado e de erros de rede

## Tecnologias

- React + TypeScript + Vite
- Tailwind CSS e componentes shadcn/ui (Radix UI)
- React Leaflet / OpenStreetMap
- APIs ViaCEP e Nominatim

## Como rodar

```bash
git clone https://github.com/PatrickSilva04/viacepAutomaticoComCep.git
cd viacepAutomaticoComCep
npm install
npm run dev
```

Depois, acesse o endereço exibido no terminal (geralmente http://localhost:5173)
e digite um CEP válido no formulário de contato.

## Autor

Patrick Ferreira da Silva — [GitHub](https://github.com/PatrickSilva04) ·
[LinkedIn](https://www.linkedin.com/in/patrick-ferreira-a04a55155/)
