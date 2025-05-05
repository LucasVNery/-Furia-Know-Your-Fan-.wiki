


# Visao Geral

Aplicativo com foco na coleta, organização e validação das informações dos fãs da FURIA, para permitir uma conexão mais profunda com os fãs e com publico geral, ofertando experiencias mais personalizadas.

A solução vai integrar a coleta de dados, interesses nos esportes eletrônicos e outras atividades socias, com analise automatizado com uso de Inteligência Artificial, oferecendo um perfil completo para fã.


# Funcionalidades Principais

#### Cadastro de Usuário

* Coleta as informações básicas (nome, endereço, CPF) .
* interesses (Jogos, times, eventos, produtos).

#### Upload e Validação de Documentos

- Upload de documento de identificação
- Validação automática usando OCR e comparação de dados

#### Vinculação de Redes Sociais

- Conexão com Twitter, Instagram e outras plataformas
- Leitura de interações e páginas relacionadas a e-sports

#### Analise e validação de Perfil

* Análise de perfis compartilhados pelo usuário (HLTV, Liquipedia, vlr).
- Validação usando IA para confirmar envolvimento no universo e-sports.

#### Geração do Perfil de Fã

* Dashboard visual mostram informações do Fã, grau de engajamento e histórico de atividades.


# Motivação

Estudar o comportamento dos fãs, sabendo que o Brasil possui uma das principais torcidas do mundo nos cenários competitivos dos principais jogos, e essencial para entender os níveis de engajamento e criar eventos como:
* Programas de Fidelidade e acompanhamento
* Experiencias VIP’s e únicas
* Ofertas personalizadas
* Comunidades fortes e torcidas unidas e presentes

O [[Know Your Fan]] surge como uma forma de trazer novas ideias e visao para capturar essas informações e nossos fãs.


# Tecnologias usadas

- **Frontend:** Next.js (React, TypeScript, App Router)
- **Backend:** FastAPI (Python)
- **Banco de Dados:** Firebase Firestore
- **OCR:** Tesseract OCR (Python)
- **IA para Análise de Perfil:** OpenRouter
- **Autenticação Social:** OAuth2 via NextAuth.js
- **Hospedagem:** Vercel (frontend) + Render (backend)

# Fluxo Resumido do Usuário
- **Acesso:** Usuário acessa o app via web.
- **Cadastro:** Preenche dados pessoais e seleciona interesses.
- **Upload de Documento:** Envia foto de documento para validação.
- **Vincula Redes Sociais:** Autoriza leitura de suas contas.
- **Análise de Perfil:** IA analisa os dados coletados.
- **Dashboard:** Usuário visualiza seu perfil completo como fã.
