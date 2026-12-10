# 🎨 VozesDaArte — Mobile

Aplicação Mobile do projeto **VozesDaArte**, desenvolvida para aproximar artistas e público, permitindo que usuários explorem manifestações artísticas, conheçam artistas e acompanhem publicações e eventos.

O aplicativo disponibiliza diferentes funcionalidades de acordo com o perfil de acesso, oferecendo recursos específicos para artistas e usuários.

## 🚀 Tecnologias utilizadas

- **React Native** — Desenvolvimento de aplicações mobile.
- **Expo** — Ferramentas e ambiente de desenvolvimento.
- **TypeScript** — Tipagem estática.
- **React** — Construção das interfaces.
- **React Navigation** — Navegação entre telas.
- **Axios** — Comunicação com a API.
- **Expo SecureStore** — Armazenamento seguro de informações de autenticação.
- **Expo Image Picker** — Seleção de imagens.

## ⚙️ Instalação e execução

### 1. Clonar o repositório

```bash
git clone https://github.com/gabrieleCavalcanti/Mobile-VozesDaArte.git
```

### 2. Acessar a pasta

```bash
cd Mobile-VozesDaArte
```

### 3. Instalar as dependências

```bash
npm install
```

### 4. Configurar as variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto:

```env
EXPO_PUBLIC_API_URL=
```

Informe o endereço da API do VozesDaArte.

**Atenção:** ao executar em um dispositivo físico, utilize o endereço IP local do computador que está executando a API, em vez de `localhost`.

### 5. Executar o aplicativo

Inicie o Expo:

```bash
npx expo start
```

Após iniciar, utilize o QR Code exibido no terminal para abrir o aplicativo em um dispositivo compatível.

## 📱 Funcionalidades

### Usuário

- Cadastro e autenticação.
- Gerenciamento de perfil.
- Seleção de categorias de interesse.
- Exploração de artistas.
- Visualização de publicações.
- Curtidas e favoritos.
- Consulta de eventos.

### Artista

- Cadastro e autenticação.
- Gerenciamento de perfil artístico.
- Atualização de foto de perfil e capa.
- Gerenciamento de endereço.
- Criação e gerenciamento de publicações.
- Destaque e arquivamento de publicações.
- Cadastro e gerenciamento de eventos.
- Gerenciamento de imagens.

## 🔗 Integração com a API

O aplicativo realiza requisições à API do VozesDaArte para consultar, cadastrar, atualizar e gerenciar as informações da plataforma.

A comunicação é configurada por meio da variável `EXPO_PUBLIC_API_URL`.

[Repositório da API — VozesDaArte](https://github.com/gabrieleCavalcanti/API-VozesDaArte)

## 🎨 Protótipos

Os protótipos das interfaces estão disponíveis no Figma:

- [Protótipo do Artista](https://www.figma.com/proto/F8yo5Rm04k1whHAZTUI9Cs/Projeto---VozesDaArte?node-id=42-390&p=f&t=NniEA4MPfhGI9YJe-1&scaling=contain&content-scaling=fixed&page-id=42%3A174)
- [Protótipo do Usuário](https://www.figma.com/proto/F8yo5Rm04k1whHAZTUI9Cs/Projeto---VozesDaArte?node-id=55-673&p=f&t=DUE7A1EjIWbbAAXf-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1)

## 👩‍💻 Equipe de desenvolvimento

- Lizandra Gomes de Souza
- Gabriele Furlan Cavalcanti
- Ana Luiza Cardoso Podavi
- Maria Eduarda Correia da Silva
- Andiara de Moura

## 🔗 Projeto principal

[Projeto VozesDaArte](https://github.com/gabrieleCavalcanti/Projeto---VozesDaArte)

---

**VozesDaArte — Dando visibilidade à arte e aproximando pessoas da cultura.**
