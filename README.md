<h1 align="center">📱 App Finanças</h1>

<p align="center">
  Interface mobile de conta digital feita em React Native com Expo, com visual inspirado no Nubank.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React_Native-0.71-61DAFB?logo=react&logoColor=white" alt="React Native 0.71" />
  <img src="https://img.shields.io/badge/Expo-SDK_48-000020?logo=expo&logoColor=white" alt="Expo SDK 48" />
  <img src="https://img.shields.io/badge/plataformas-Android_|_iOS_|_Web-8000ff" alt="Android, iOS e Web" />
</p>

---

## 📌 Sobre o projeto

Um app de finanças pessoais com a cara de um banco digital: cabeçalho roxo com o nome do usuário, card de **saldo e gastos**, atalhos de ações em carrossel e a lista das **últimas movimentações**.

O foco foi **UI mobile**: montar a tela inteira com componentes do React Native, `StyleSheet` e Flexbox, chegando perto do visual e da fluidez de um app de banco real.

> ⚠️ Projeto de estudo, sem vínculo com o Nubank. Os dados exibidos são fictícios e ficam fixos no código.

## ✨ Funcionalidades

- **Header** com nome do usuário e botão de perfil, ajustado à altura da status bar do dispositivo
- **Card de saldo** sobreposto ao header, com saldo em verde e gastos em vermelho
- **Carrossel horizontal de ações**: Entradas, Compras, Carteira, Boletos, Ler QRCode e Conta
- **Lista de movimentações** (`FlatList`) com data, descrição e valor
- **Valores ocultos por padrão**: um *skeleton* esconde o valor e um toque na movimentação mostra ou esconde, como nos apps de banco
- Cores diferentes para **entradas** (verde) e **despesas** (vermelho, com sinal negativo)

## 🛠️ Tecnologias

| Tecnologia | Uso |
|---|---|
| [React Native 0.71](https://reactnative.dev/) | Componentes nativos (`View`, `Text`, `FlatList`, `ScrollView`, `TouchableOpacity`) |
| [Expo SDK 48](https://expo.dev/) | Ambiente de desenvolvimento e execução no celular/emulador |
| [@expo/vector-icons](https://icons.expo.fyi/) | Ícones AntDesign e Feather |
| `StyleSheet` + Flexbox | Layout e estilização |
| `useState` | Controle de exibição dos valores |

## 🗂️ Estrutura

```
src/
├── components/
│   ├── Header/      # Barra superior com nome e botão de perfil
│   ├── Balance/     # Card de saldo e gastos
│   ├── Actions/     # Carrossel horizontal de atalhos
│   └── Moviments/   # Item da lista com valor oculto/visível
└── pages/
    └── Home/        # Tela principal que compõe os componentes
App.js               # Ponto de entrada
```

## 🚀 Como rodar

**Pré-requisitos:** Node.js 16+ e o app **Expo Go** no celular ([Android](https://play.google.com/store/apps/details?id=host.exp.exponent) / [iOS](https://apps.apple.com/app/expo-go/id982107779)), ou um emulador Android/iOS.

```bash
# 1. Clone o repositório
git clone https://github.com/DiegoReso/React-Native-Financas.git
cd React-Native-Financas

# 2. Instale as dependências
npm install

# 3. Inicie o projeto
npm start
```

Depois é só **escanear o QR Code** com o Expo Go ou usar um dos atalhos:

```bash
npm run android   # abre no emulador Android
npm run ios       # abre no simulador iOS (macOS)
npm run web       # abre no navegador
```

## 📚 O que pratiquei

- Componentização em React Native e passagem de dados via **props**
- Layout com **Flexbox** e sobreposição de elementos (margem negativa + `zIndex`)
- Listas performáticas com **FlatList** e rolagem horizontal com **ScrollView**
- Estado local para interação (mostrar/ocultar valores)
- Tratamento da **StatusBar** para Android e iOS

## 🔮 Próximos passos

- [ ] Cadastro de entradas e despesas pelos botões de ação
- [ ] Persistência dos dados (AsyncStorage ou API)
- [ ] Cálculo automático de saldo e gastos a partir das movimentações
- [ ] Navegação entre telas com React Navigation

## 👨‍💻 Autor

Feito por **Diego Reis**: [GitHub](https://github.com/DiegoReso)
