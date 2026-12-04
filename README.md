# Snapclima | Aplicativo Meteorológico

<p align="center">
  <img src="https://img.shields.io/badge/Status-Concluído-brightgreen?style=flat-square" alt="Status"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3"/>
</p>

> **Aplicativo web simples e eficiente para consulta de previsão do tempo em tempo real**

## 🎯 Sobre o Projeto

**Snapclima** é uma aplicação web que fornece informações meteorológicas detalhadas para qualquer cidade do mundo. Construído do zero com JavaScript puro, utiliza uma API de clima para exibir dados atualizados.

## 🔥 Principais Características

- ✅ **Consulta em Temp Real:** Busca dados de clima via API OpenWeatherMap
- ✅ **Interface Intuitiva:** Design limpo e fácil de usar
- ✅ **Busca por Cidade:** Pesquisa rápida de qualquer localização
- ✅ **Detalhes Meteorológicos:** Temperatura, umidade, vento, nascer/pôr do sol
- ✅ **Totalmente Gratuito:** Sem necessidade de cadastro

## 🚀 Tecnologias Utilizadas

| Tecnologia | Versão | Uso |
|------------|--------|-----|
| **JavaScript** | ES6+ | Lógica da aplicação |
| **HTML5** | - | Estrutura semantica |
| **CSS3** | - | Estilização |
| **OpenWeatherMap API** | - | Dados meteorológicos |
| **Fetch API** | - | Requisições HTTP |

## 📦 Estrutura do Projeto

```
Snapclima/
├── assets/                          # Recursos visuais
│   ├── search-icon.svg              # Ícone de busca
│   ├── loading-icon.svg             # Spinner de carregamento
│   └── [outros-icones]              # Icones do projeto
├── index.html                       # Estrutura HTML
├── style.css                        # Estilos CSS
├── app.js                           # Lógica JavaScript
└── README.md                        # Documentação
```

## 🔧 Configuração

### Configuração da API

Para usar a aplicação, é necessário uma chave API do OpenWeatherMap:

```javascript
// Substitua pela sua API key
const api_key = "SUA_API_KEY_AQUI";
```

### Obtenha sua API Key

1. Acesse [OpenWeatherMap](https://openweathermap.org/api)
2. Crie uma conta gratuita
3. Gere uma API key
4. Substitua no código `app.js`

### Chaves API Atual

⚠️ **Importante:** A API key incluída no repositório pode ter expirado. Recomenda-se gerar uma nova.

## 🛠️ Como Executar

### Execução Local

```bash
# 1. Clone o repositório
git clone https://github.com/Ricardo-Barbosantos/Snapclima.git
cd Snapclima

# 2. (Opcional) Obtenha uma API key gratuita do OpenWeatherMap

# 3. Abra no navegador
# Arraste o index.html para o navegador
# OU use um servidor local
npx serve .
# ou
python -m http.server 8000
# e acesse http://localhost:8000
```

### Funcionalidades Implementadas

#### JavaScript Principal (`app.js`)

```javascript
// Funções principais:
- buscarClima(cidade)         // Busca dados do clima
- mostrarClima(dados)         // Exibe na interface
- buscacaoPorEnter()          // Busca com tecla Enter
- mostrarErro(mensagem)       // Tratamento de erro
- obterData()                 // Formata data atual
- obterIconeClima()            // Mapeia ícones do clima
```

## 📊 Dados Exibidos

### Informações Meteorológicas

| Campo | Descrição |
|-------|-----------|
| **Temperatura** | Valor atual em °C |
| **Descrição** | Condições (ensolarado, chuvoso, etc.) |
| **Velocidade do Vento** | km/h |
| **Umidade** | % |
| **Sensação Térmica** | Como o ar se sente |
| **Nascer do Sol** | Horário local |
| **Pôr do Sol** | Horário local |
| **Nome da Cidade** | Localização atual |

### Ícones Utilizados

- Weather Icons API (via OpenWeatherMap)
- Ícones próprios em `/assets/`

## 🎨 Design System

### Layout Responsivo

```
Desktop:    3 colunas para dados
Tablet:     2 colunas para dados
Mobile:     1 coluna empilhada
```

### Paleta de Cores

| Elemento | Cor | Uso |
|----------|-----|-----|
| Background | #f0f2f5 | Interface |
| Temperatura | #1a1a1a | Texto principal |
| Dados | #555555 | Texto secundário |
| CTA | #1890ff | Botões |

## 🌐 Deploy

### Hospedagem Recomendada

- **GitHub Pages** - Gratuito, ideal para projetos estáticos
- **Netlify** - Deploy com CI/CD automático
- **Vercel** - Otimizado para performance

### Passos para Deploy

```bash
# 1. Forçar atualização
npm run build # (se usar bundler)

# 2. Deploy
git add .
git commit -m "docs: add README and project structure"
git push origin main
```

## 📱 Funcionalidades Futuras

### Roadmap

- [ ] Cache de cidades recentes
- [ ] Previsão de 5 dias
- [ ] Horóscopo do clima
- [ ] Compartilhamento nas redes
- [ ] Modo escuro

## 📊 Métricas de Uso

### Estimativas de Performance

- **Tamanho Total:** ~50KB (sem imagens grandes)
- **Carregamento:** < 1 segundo em conexão rápida
- **API Calls:** 1 chamada por busca
- **Cache:** Navegador (ícones e CSS)

## 🔗 APIs Utilizadas

| API | Uso | Limits |
|-----|-----|--------|
| **OpenWeatherMap** | Dados climáticos | 1.000 chamadas/dia (grátis) |
| **Geocoding API** | Conversão cidade → coordenadas | Incluída na OpenWeatherMap |

## ⚠️ Limitações

- **API Key Gratuita:** Limite de chamadas diárias
- **Dados Horários:** Apenas atualização por busca
- **Sem Backend:** Não armazena preferências localmente

## 🤝 Contato

**Desenvolvedor:** Ricardo Barbosa  
**E-mail:** ricardo.barbosanto@gmail.com  
**WhatsApp:** +77 99833-4081

## 📚 Referências

- [Documentação OpenWeatherMap](https://openweathermap.org/api)
- [JavaScript Fetch API](https://developer.mozilla.org/pt-BR/docs/Web/API/Fetch_API)
- [CSS Tricks - Responsive Design](https://css-tricks.com/)

## 📄 Licença

MIT License - Você pode usar livremente este código para fins educacionais e pessoais.