# MBgen - Mighty Blade API & Character Sheet

O **MBgen** é uma solução completa de backend e frontend para o sistema de RPG brasileiro **Mighty Blade**. Ele fornece uma API robusta para servir dados estruturados do sistema e uma interface interativa para criação de fichas de personagem.

## 🚀 Funcionalidades

### 1. API REST (FastAPI)
Todos os dados do sistema estão estruturados em JSON e disponíveis via endpoints:
- `GET /api/races`: Lista todas as raças com atributos e habilidades automáticas.
- `GET /api/classes`: Lista todas as classes e bônus de atributos.
- `GET /api/habilidades`: Consulta o catálogo completo de habilidades gerais.
- `GET /api/cidades`: Informações geográficas e políticas sobre as metrópoles de Tebryn.
- `GET /api/races/{nome}`: Detalhes específicos de uma raça.

### 2. Ficha de Personagem Interativa
Disponível em `/api/chargen`, oferece uma interface dividida:
- **Painel de Seleção:** Escolha dinâmica de Raça, Classe e Habilidades.
- **Cálculo Automático:** Atributos (Força, Agilidade, etc.), PV, PM, Defesa e Iniciativa calculados em tempo real.
- **Suporte a Regras:** Inclusão de bônus de atributo para Humanos e descrições físicas/mecânicas.

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** Python 3.12+
- **Framework:** FastAPI
- **Servidor:** Granian (ASGI)
- **Gerenciamento de Pacotes:** `uv`
- **Frontend:** HTML5, CSS3 (Modern Dark Mode) e Vanilla JavaScript

## 📦 Como Executar

Certifique-se de ter o `uv` instalado em seu sistema.

1. Instale as dependências:
   ```bash
   uv sync
   ```

2. Execute o servidor:
   ```bash
   uv run granian --interface asgi src.main:app --reload
   ```

3. Acesse a API em `http://localhost:8000/api` e a ficha em `http://localhost:8000/api/chargen`.

## 📂 Estrutura do Projeto

- `data/`: Base de dados estruturada em arquivos JSON.
- `src/`: Código-fonte da aplicação (Schemas Pydantic, Endpoints e Lógica).
- `docs/`: Documentação e planejamento do projeto.

---
Desenvolvido para a comunidade de Mighty Blade. 🛡️🗡️
