# HealthHub

## Para a banca

- **Versão avaliada:** a da etiqueta `tcc-rodada-final-6`. Para abri-la:

  ```bash
  git clone https://github.com/MikaelDiogo/HealthHub_Mono.git
  cd HealthHub_Mono
  git fetch --tags
  git switch --detach tcc-rodada-final-6
  ```

  A branch `evolucao-estrutura` (a padrão do GitHub) tem o mesmo código da etiqueta; o que vem depois dela é só documentação.
- **Usuários de teste** (criados por `npm run seed`): `medico@healthhub.com`, `enfermeiro@healthhub.com` e `recepcionista@healthhub.com`. **As senhas não estão no repositório**: cada uma vem da variável `SEED_*_SENHA` que você escolhe no seu `.env` (passo 3).
- **Tempo estimado:** de 10 a 15 minutos. A instalação das dependências dos dois pacotes levou cerca de 2 minutos num clone limpo; o download da imagem do PostgreSQL depende da sua conexão e não foi medido.
- **Resumo da execução** (detalhes e explicações nos passos 1 a 7 mais abaixo):

  ```bash
  cd HealthHub-BackEnd && npm ci && cp .env.example .env   # edite o .env: SECRET_KEY, DB_*, SEED_*_SENHA; comente a linha DATABASE_URL
  docker compose up -d                                     # PostgreSQL na porta 5433
  npm run migration:run                                    # cria as tabelas
  npm run seed                                             # cria os 3 usuários
  npm run dev                                              # terminal 1: API em http://localhost:3001
  cd ../HealthHub-Project && npm ci                        # terminal 2
  npm run dev                                              # app em http://localhost:5173
  ```
- **Sem chave da Groq tudo funciona, menos a IA** (veja "Como o sistema funciona sem IA" e "Como obter a chave da Groq" no fim desta página).
- Se algo falhar, veja "Problemas comuns" no fim desta página.

---

Sistema de gestão hospitalar com triagem inteligente para unidades de pequeno e médio porte.

Substitui fichas de papel por um fluxo digital completo: cadastro de pacientes, esteira de cuidado com registro da classificação de risco, registro seriado de sinais vitais, assistente clínico de IA, chat interno em tempo real e histórico de visitas.

---

## Repositórios

| Pasta | Descrição | README |
|---|---|---|
| `HealthHub-BackEnd/` | API REST + WebSocket — NestJS 10 + PostgreSQL | [Backend README](HealthHub-BackEnd/Readme.md) |
| `HealthHub-Project/` | SPA React — dashboard + triagem mobile + chat | [Frontend README](HealthHub-Project/Readme.md) |

---

## Início rápido (desenvolvimento local)

### 1. Pré-requisitos

- Node.js 22.12 ou superior (testado em 24.20.0; o piso vem do campo `engines` do Vitest 5, usado em `npm test`)
- Docker + Docker Compose
- (Opcional) Conta na [Groq](https://console.groq.com) para obter a `GROQ_API_KEY` (IA clínica e transcrição de áudio). Sem ela tudo funciona, menos a IA

### 2. Clonar e instalar

```bash
git clone https://github.com/MikaelDiogo/HealthHub_Mono.git
cd HealthHub_Mono

# Backend
cd HealthHub-BackEnd && npm install && cd ..

# Frontend
cd HealthHub-Project && npm install && cd ..
```

### 3. Configurar o backend

```bash
cd HealthHub-BackEnd
cp .env.example .env
```

Preencha o `.env` com no mínimo:

```env
# Gere com: node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
SECRET_KEY=sua_chave_aqui

# Banco local via Docker (valores já configurados no docker-compose.yml)
DB_HOST=localhost
DB_PORT=5433
DB_USER=postgres
DB_PASS=healthhub2026
DB_NAME=healthhub

# IA — sem esta chave as rotas de chat e áudio retornam 503
GROQ_API_KEY=sua_chave_groq

# Senhas para os usuários de teste
SEED_MEDICO_SENHA=senha_forte_aqui
SEED_RECEPCIONISTA_SENHA=senha_forte_aqui
SEED_ENFERMEIRO_SENHA=senha_forte_aqui
```

> **Atenção (banco):** no `.env.example` a linha `DATABASE_URL` vem com um valor de exemplo. Se `DATABASE_URL` estiver definida, ela tem **prioridade** e os campos `DB_*` são ignorados; para usar `DB_*` (Docker local), apague ou comente a linha `DATABASE_URL`.
>
> **Depois de editar o `.env`, reinicie o backend:** as variáveis são lidas quando ele inicia.

Variáveis que mudam o comportamento (detalhes em [`HealthHub-BackEnd/Readme.md`](HealthHub-BackEnd/Readme.md)):

| Variável | Efeito |
|---|---|
| `NODE_ENV` | `production` faz o CORS aceitar só as origens de `ALLOWED_ORIGINS`, limita o login a 10 tentativas por IP a cada 15 minutos (fora de produção são 100), desliga o Swagger por padrão e desliga os logs de SQL. Qualquer outro valor é tratado como desenvolvimento |
| `ALLOWED_ORIGINS` | Lista de origens do navegador permitidas no CORS, separadas por vírgula. **Só é lida em produção**; fora dela o CORS aceita apenas `localhost` nas portas 3000, 5173, 5174, 5175 e 4173 |
| `SWAGGER_ENABLED` | `true` liga o Swagger (`/api/docs`) em qualquer ambiente; `false` desliga em qualquer ambiente; sem a variável, fica ligado fora de produção e desligado em produção |

### 4. Subir o banco de dados (PostgreSQL via Docker)

```bash
cd HealthHub-BackEnd
docker compose up -d
```

Aguarde o container subir (~5 s) e confirme:

```bash
docker compose ps
# STATUS deve ser "running"
```

**Conexão direta ao banco (para GUI ou psql):**

| Campo | Valor |
|---|---|
| Host | `localhost` |
| Port | `5433` |
| User | `postgres` |
| Password | `healthhub2026` |
| Database | `healthhub` |

```bash
# Acessar via psql dentro do container
docker exec -it healthhub-db psql -U postgres -d healthhub
```

### 5. Rodar as migrations e criar usuários

```bash
cd HealthHub-BackEnd
npm run migration:run   # cria todas as tabelas
npm run seed            # cria os 3 usuários de desenvolvimento
```

O seed **para com erro** se faltar alguma das variáveis `SEED_MEDICO_SENHA`, `SEED_RECEPCIONISTA_SENHA` ou `SEED_ENFERMEIRO_SENHA`. Os e-mails dos usuários mudam com `SEED_MEDICO_EMAIL`, `SEED_RECEPCIONISTA_EMAIL` e `SEED_ENFERMEIRO_EMAIL`; sem elas valem os e-mails padrão da tabela do passo 7. Se o usuário já existe (mesmo e-mail), o seed não o altera, então mudar a senha no `.env` depois não troca a senha já gravada.

### 6. Iniciar backend e frontend

Em dois terminais separados:

```bash
# Terminal 1 — Backend
cd HealthHub-BackEnd
npm run dev
# API em http://localhost:3001
```

```bash
# Terminal 2 — Frontend
cd HealthHub-Project
npm run dev
# App em http://localhost:5173
```

### 7. Acessar o sistema

Abra **http://localhost:5173** e faça login com um dos usuários criados pelo seed:

| E-mail | Papel | Acesso |
|---|---|---|
| `medico@healthhub.com` | Médico | Todas as telas |
| `enfermeiro@healthhub.com` | Enfermeiro | Dashboard, triagem, sinais vitais, IA, chat |
| `recepcionista@healthhub.com` | Recepcionista | Esteira de cuidado, cadastro, chat |

Senha: conforme definido nas variáveis `SEED_*_SENHA` do seu `.env`. Os e-mails da tabela são os **padrão**: se você definiu `SEED_*_EMAIL`, use esses.

### Regra do cadastro de paciente

**Só o nome é obrigatório.** CPF, RG, idade, sexo, telefone, endereço, alergias, medicamentos e anamnese são opcionais (campo vazio vira `NULL`; o formato só é validado quando há valor; o CPF é único quando informado). O sexo é escolhido em uma lista (Masculino/Feminino) e gravado como `M`/`F`. Se o nome não for conhecido (por exemplo, paciente inconsciente), marque **Nome desconhecido**: o sistema grava "Paciente não identificado (#xxxx)" e marca o paciente como **nome provisório**, com um selo visível nas telas, até alguém corrigir o nome pela edição do paciente (médico e enfermeiro). Detalhes, justificativa e riscos em `DOCUMENTO_ENGENHARIA_SOFTWARE.md`, seção 7.4.

### Verificação de saúde

`GET /health` (sem autenticação) devolve o estado da API e do banco; é o endpoint usado para medir disponibilidade.

### Alertas de sinais vitais e chave `ALERTAS_SEM_FONTE`

Os limiares de alerta (FC, SpO₂, temperatura e **pressão arterial**) ficam centralizados, cada um com a sua fonte, em `HealthHub-BackEnd/src/config/limiares-sinais-vitais.ts` e `HealthHub-Project/src/config/limiaresSinaisVitais.ts`. Desde a rodada 3 **todos têm fonte documental** (POP.HC-UFTM-DENF.003 v6, NEWS2, critérios de SIRS, diretrizes da SBC e linha de cuidado do Ministério da Saúde): temperatura crítica `>= 39,1 °C`, pressão crítica PAS `<= 90`, PAS `>= 180` ou PAD `>= 120`, pressão em atenção PAS 91 a 100, PAS `>= 140` ou PAD `>= 90`. A pressão continua texto livre (`120/80`, `120x80`); formato inválido não gera alerta. A chave `ALERTAS_SEM_FONTE` (backend) e `VITE_ALERTAS_SEM_FONTE` (frontend) segue existindo (padrão `true`; `false` desliga só limiares com `fonte: null`), mas **hoje nenhum limiar está sem fonte, então ela não desliga nenhum alerta real**. Os limiares **não** são validação clínica; "atenção" e "crítico" são convenção do projeto. Evidências e conferência das fontes: `evidencias_tcc/rodada_final_3/`.

---

## Testes e verificação

```bash
# Testes e build (devem passar nos dois pacotes)
cd HealthHub-BackEnd && npm test && npm run build
cd HealthHub-Project && npm test && npm run build
```

A verificação ponta a ponta (22 cenários, S1 a S8, TF01 a TF09, concorrência e desempenho) roda em **banco de teste isolado**, com dados fictícios e a IA simulada: os scripts e o passo a passo estão em [`evidencias_tcc/scripts_verificacao/README.md`](evidencias_tcc/scripts_verificacao/README.md).

## Onde estão os materiais do TCC

- `benchmark/`: harness, vinhetas e CSVs por chamada do benchmark dos modelos (com o README que conferiu a Tabela 2 e a verificação de pensamento estendido).
- `evidencias_tcc/`: evidências por rodada de testes: `rodada_final/` e `rodada_final_2/`; `rodada_final_3/` (limiares de alerta com fonte e pressão arterial); `rodada_final_4/` (erro 429 da IA e textos legais); `rodada_final_5/` (conferência de CID na tabela do DATASUS e nome do paciente fora do histórico da IA); `rodada_final_6/` (textos legais, `.env.example` e README alinhados ao código). Também os scripts de verificação (`scripts_verificacao/`) e `LEIA-ME_EVIDENCIAS_ANTIGAS.md`, que lista o que é anterior à mudança do cadastro.
- Relatórios de resultado: na raiz, `RESULTADOS_PARA_TCC.md` e `RESULTADOS_PARA_TCC_2.md` (resultados por rodada, com números, caminhos das evidências e limitações) e `RESULTADOS_PARA_TCC_4.md` (limiares de alerta com fonte). Em `evidencias_tcc/`: `rodada_final_4/RESULTADOS_PARA_TCC_5.md`; `rodada_final_5/RESULTADOS_PARA_TCC_6.md` (tentativa incompleta da conferência de CID, mantida como histórico) e `rodada_final_5/RESULTADOS_PARA_TCC_7.md` (versão final da rodada 5); `rodada_final_6/RESULTADOS_PARA_TCC_8.md`.
- Etiquetas (cada uma marca uma versão publicada de uma rodada): `tcc-rodada-final-2`, `tcc-rodada-final-3`, `tcc-rodada-final-3-1`, `tcc-rodada-final-4`, `tcc-rodada-final-5` e `tcc-rodada-final-6`. As etiquetas `pre-rodada4`, `pre-rodada5` e `pre-rodada6` são pontos de restauração anteriores a cada rodada.

### Como abrir a versão da banca

A versão da banca é a da etiqueta `tcc-rodada-final-6`:

```bash
git clone https://github.com/MikaelDiogo/HealthHub_Mono.git
cd HealthHub_Mono
git fetch --tags
git switch --detach tcc-rodada-final-6
```

`--detach` abre o código exatamente como foi testado (leitura; para voltar ao desenvolvimento, `git switch evolucao-estrutura`). Depois siga o "Início rápido" acima.

---

## Arquitetura resumida

```
HealthHub-BackEnd/          HealthHub-Project/
  src/                        src/
    modules/                    pages/
      auth/                       Login · Dashboard
      patients/                   Patients · Monitoring
      sinais-vitais/              Alerts · Chat
      fila/           ←HTTP→      ExportPDF · MobileTriage
      visitas/       ←WebSocket→  PoliticaDados
      ai/ (Groq)                components/ · context/
      chat/ (WS)                services/ · utils/
    shared/guards/
    database/migrations/
  docker-compose.yml
```

---

## Documentação técnica

O documento completo de Engenharia de Software está na raiz do monorepo: [`DOCUMENTO_ENGENHARIA_SOFTWARE.md`](DOCUMENTO_ENGENHARIA_SOFTWARE.md).

Contém: requisitos funcionais e não-funcionais, diagramas de arquitetura C4, diagramas de classes, DER conceitual/lógico/físico por subsistema, diagramas de sequência e de estados, especificação completa da API, análise de segurança (STRIDE), débitos técnicos identificados, estratégia de testes e roadmap.

---

## Comandos úteis

```bash
# Verificar containers do banco
docker compose -f HealthHub-BackEnd/docker-compose.yml ps

# Parar o banco (mantém dados)
docker compose -f HealthHub-BackEnd/docker-compose.yml stop

# Destruir banco e dados
docker compose -f HealthHub-BackEnd/docker-compose.yml down -v

# Gerar nova migration após alterar uma entidade
cd HealthHub-BackEnd && npm run migration:generate

# Reverter última migration
cd HealthHub-BackEnd && npm run migration:revert

# Build de produção do frontend
cd HealthHub-Project && npm run build
```

---

## Como obter a chave da Groq

A chave só é necessária para o assistente clínico de IA e a transcrição de áudio.

1. Crie uma conta em [console.groq.com](https://console.groq.com).
2. Abra **API Keys** e crie uma chave.
3. Cole o valor em `GROQ_API_KEY` no `.env` do backend (`HealthHub-BackEnd/.env`) e reinicie o backend.
4. A chave é **pessoal**: não a compartilhe e **nunca a commite** (o `.env` já está no `.gitignore`).

Se a conta tiver limite de requisições e ele for excedido, o provedor responde 429. O backend repassa isso com a mensagem "O assistente de IA está com muitas solicitações no momento. Aguarde cerca de um minuto e tente novamente." e a tela a mostra, sem inventar resposta clínica (caso de teste TF08).

## Como o sistema funciona sem IA

Sem `GROQ_API_KEY` o backend sobe normalmente (só avisa no console) e **todo o resto funciona**: login, cadastro de pacientes, esteira de cuidado, classificação de risco, sinais vitais e alertas, chat interno entre usuários, histórico de visitas e exportação em PDF. Só as duas rotas de IA, `POST /patients/:id/chat` (assistente clínico) e `POST /patients/:id/chat/audio` (transcrição), respondem **503** ("Assistente clínico não configurado neste ambiente.").

## Problemas comuns

| Sintoma | Causa e solução |
|---|---|
| `npm run seed` termina com "variáveis de ambiente de senha faltando" | Falta alguma de `SEED_MEDICO_SENHA`, `SEED_RECEPCIONISTA_SENHA` ou `SEED_ENFERMEIRO_SENHA` no `HealthHub-BackEnd/.env`. Preencha as três e rode de novo. Se o usuário já existia, o seed não troca a senha já gravada. |
| `migration:run`, `seed` ou o backend não conectam ao banco, mesmo com `DB_*` preenchidos (erro `getaddrinfo ENOTFOUND host`) | A linha `DATABASE_URL` de exemplo do `.env.example` continua ativa e tem prioridade: os campos `DB_*` são ignorados. Apague ou comente a `DATABASE_URL`. |
| `docker compose up -d` falha porque a porta 5433 está em uso | Outro programa usa a 5433. Troque o lado esquerdo de `"5433:5432"` em `HealthHub-BackEnd/docker-compose.yml` (por exemplo `"5434:5432"`) e use o mesmo número em `DB_PORT` no `.env`. |
| Chat clínico e áudio respondem 503 | `GROQ_API_KEY` vazia ou ausente. Veja "Como obter a chave da Groq". O resto do sistema não depende dela. |
| Mudei o `.env` e nada mudou | As variáveis só são lidas quando o backend inicia. Pare o backend (Ctrl+C) e rode `npm run dev` de novo. |
| A tela abre, mas as chamadas falham com erro de CORS | Fora de produção o CORS só aceita a tela em `http://localhost` nas portas 3000, 5173, 5174, 5175 ou 4173. Abra `http://localhost:5173` (não `127.0.0.1` nem o IP da máquina). Com `NODE_ENV=production` valem só as origens de `ALLOWED_ORIGINS`. |

---

## Licença

O código do HealthHub é distribuído sob a licença MIT: veja o arquivo [`LICENSE`](LICENSE). Projeto desenvolvido como Trabalho de Conclusão de Curso (ADS, FPO, 2026).

**Materiais de terceiros.** A licença do projeto **não** é afirmada para estes materiais, que seguem as condições de cada fonte:

- A tabela CID-10 em `HealthHub-BackEnd/src/modules/ai/data/cid10/` é do DATASUS / Ministério da Saúde.
- As 48 vinhetas do benchmark (`benchmark/`) vêm de Levine et al. (2024, *The Lancet Digital Health*).
