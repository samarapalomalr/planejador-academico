<p align="center">
  <img src="docs/assets/banner.svg" alt="Planejador Acadêmico" width="100%"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-0F172A?style=for-the-badge&logo=tailwindcss&logoColor=38BDF8"/>
  <img src="https://img.shields.io/badge/C%2B%2B_%2F_Crow-00599C?style=for-the-badge&logo=cplusplus&logoColor=white"/>
  <img src="https://img.shields.io/badge/Firebase-DD2C00?style=for-the-badge&logo=firebase&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white"/>
</p>

<p align="center">
  Trabalho prático de <b>Engenharia de Software II (BCC323)</b> · Ciência da Computação · <b>UFOP</b><br/>
  Desenvolvido em equipe com Scrum, sprints, revisão de código e integração contínua.
</p>

---

## 🎬 Demonstração

<p align="center">
  <img src="docs/assets/planejador-demo.gif" alt="Demonstração do Planejador Acadêmico" width="100%"/>
</p>
<p align="center"><a href="docs/assets/planejador-demo.mp4">▶ Ver o vídeo completo</a></p>

## 🎯 O problema

Montar a grade do semestre é trabalhoso: é preciso conferir pré-requisitos, evitar choques de horário e acompanhar quanto do curso já foi concluído. O **Planejador Acadêmico** reúne tudo isso em um só lugar, para **alunos** e **coordenadores de curso**.

## ✨ Funcionalidades

| | Funcionalidade | O que faz |
|---|---|---|
| 🔐 | **Cadastro e login** | Autocadastro do aluno com curso e período, verificação de e-mail e recuperação de senha (Firebase Auth) |
| 📊 | **Progresso acadêmico** | Barra de integralização do curso e disciplinas separadas em concluídas, em andamento e disponíveis |
| 🧩 | **Matriz curricular** | Visualização da matriz com pré-requisitos e marcação de disciplinas concluídas |
| 📄 | **Importação de histórico** | Leitura do histórico escolar em PDF para preencher as disciplinas concluídas |
| 🗓️ | **Montagem da grade** | Simulação do semestre com alerta de choque de horário e bloqueio de disciplinas sem pré-requisito |
| 📅 | **Rotina semanal** | Calendário da semana com as disciplinas escolhidas e exportação dos horários |
| 🛠️ | **Painel do coordenador** | Cadastro e edição de disciplinas, turmas, vagas e importação da matriz curricular |

## 🏗️ Arquitetura

```mermaid
flowchart LR
    U([Aluno / Coordenador]) --> F[Frontend<br/>React 19 · TypeScript · Tailwind]
    F -- login e cadastro --> A[(Firebase<br/>Authentication)]
    F -- /api com token --> B[API REST em C++<br/>Crow · CMake]
    B -- verifica token --> A
    B -- REST --> D[(Cloud Firestore)]
    subgraph Backend em camadas
        B --> DOM[domain<br/>Aluno · Curso · Disciplina]
        B --> APP[application<br/>serviços acadêmicos]
        B --> INF[infrastructure<br/>auth · firestore]
    end
    CI[GitHub Actions<br/>lint · testes · e2e] -. deploy .-> H[Firebase Hosting]
```

- **Frontend:** React 19 + Vite + TypeScript, Tailwind CSS 4, telas baseadas no protótipo do Figma, navegação por hash e layout responsivo.
- **Backend:** API REST em C++ com Crow, organizada em `domain`, `application` e `infrastructure`. O domínio compila sem depender de rede ou banco. Contrato documentado em [OpenAPI](backend/openapi.json).
- **Dados e autenticação:** Firebase Authentication e Cloud Firestore, com Security Rules testadas.
- **Qualidade:** testes unitários (Vitest), de integração (regras do Firestore), end-to-end (Playwright) e do backend em C++, rodando no CI a cada pull request.
- **Ambiente:** Docker Compose e emuladores do Firebase para desenvolver sem tocar em dados reais.

## 👩🏽‍💻 Minha contribuição

Sou **Samara Paloma** ([@samarapalomalr](https://github.com/samarapalomalr)), desenvolvedora frontend da equipe:

- **Autocadastro do aluno** ([#16](https://github.com/motavdd/BCC323-TPEng2/issues/16)): tela de cadastro com validação dos campos, hook `useRegistration` e integração com o serviço de autenticação.
- **Barra de progresso e listagem por situação** ([#74](https://github.com/motavdd/BCC323-TPEng2/issues/74), [#73](https://github.com/motavdd/BCC323-TPEng2/issues/73)): componentes `ProgressBar` e `SubjectCategories`, cálculo do progresso em `utils/progress.ts` e testes unitários e e2e.
- **Planejamento das sprints:** documentação do planejamento da equipe.

## 🤝 Equipe

| Integrante | Papel |
|---|---|
| Matheus Mota ([@motavdd](https://github.com/motavdd)) | Scrum Master |
| César Augusto | Desenvolvimento |
| Ciro Junio | Desenvolvimento |
| Jhonata | Desenvolvimento |
| Juliana Borges | Desenvolvimento |
| Luisa Notaro ([@LuisaNotaro](https://github.com/LuisaNotaro)) | Desenvolvimento |
| Samara Paloma ([@samarapalomalr](https://github.com/samarapalomalr)) | Desenvolvimento |

<p align="center">
  <a href="https://github.com/motavdd/BCC323-TPEng2/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=motavdd/BCC323-TPEng2" alt="Contribuidores"/>
  </a>
</p>

> Esta é uma cópia do repositório original da equipe, **[motavdd/BCC323-TPEng2](https://github.com/motavdd/BCC323-TPEng2)**, com todo o histórico de commits preservado. O quadro Scrum e as issues estão no repositório original.

## 🚀 Como rodar

Pré-requisitos: Git, [Bun 1.3.14](https://bun.sh), CMake e um compilador C++ (GCC). O setup baixa Node, Ninja e Java portáteis.

```bash
# Linux
bash scripts/setup-local.sh   # prepara o ambiente
bash scripts/dev-local.sh     # sobe frontend, API e emuladores
```

```powershell
# Windows
./scripts/setup-local.ps1
./scripts/dev-local.ps1
```

Depois abra **http://127.0.0.1:5173**. O comando prepara um catálogo fictício de disciplinas no emulador. Também é possível usar Docker; veja [Ambiente](docs/AMBIENTE.md).

## 📚 Documentação

- [Requisitos e histórias de usuário](docs/requisitos.md)
- [Planejamento das sprints](docs/planejamento_das_sprints.md)
- [Plano técnico](docs/PLANO_TECNICO.md) · [Implementação](implementacao.md)
- [Guia rápido da equipe](docs/GUIA_RAPIDO.md) · [Guia de contribuição](docs/CONTRIBUICAO.md)
- [Índice completo da documentação](docs/README.md)
