# Como fazer outras coisas no HealthHub

Receitas curtas, conferidas no código. Para subir o sistema, veja o [README](README.md).

## 1. Adicionar um campo ao paciente

1. Entidade: acrescente a coluna em `HealthHub-BackEnd/src/modules/patients/domain/paciente.entity.ts` (a pasta é `domain/`, não `entities/`).
2. Gere a migration (o caminho com o nome é obrigatório) e aplique:

   ```bash
   cd HealthHub-BackEnd
   npm run migration:generate -- src/database/migrations/NomeDaMudanca
   npm run migration:run
   ```

   Confira o arquivo gerado antes de aplicar. `synchronize` é `false`: sem migration o banco não muda.
3. DTO: `src/modules/patients/presentation/dtos/create-patient.dto.ts` (o de atualização reaproveita o de criação). Com a validação global ligada, campo que não estiver no DTO é descartado.
4. Frontend: tipo em `HealthHub-Project/src/types/patient.ts`; formulário de cadastro em `src/components/Buttons/index.tsx` (`ButtonAddPatient`) e, para o celular, em `src/pages/MobileTriage/index.tsx`; edição em `src/components/Buttons/ModalEditPatient.tsx`; exibição na ficha em `src/pages/Patients/index.tsx`.

## 2. Adicionar uma rota ou módulo

Copie a estrutura de um módulo existente, por exemplo `src/modules/fila/`: `domain/` (entidade e interface do repositório), `application/` (um serviço por caso de uso), `infrastructure/` (repositório TypeORM), `presentation/` (controller e `dtos/`) e `<nome>.module.ts`. Depois registre o módulo em `src/app.module.ts`. Se criar uma **entidade nova**, inclua-a também na lista `entities` de `src/database/data-source.ts` (usada pelas migrations e pelo seed) e gere a migration.

## 3. Mudar um limiar de alerta de sinais vitais

Há duas cópias que **devem ficar iguais**: `HealthHub-BackEnd/src/config/limiares-sinais-vitais.ts` e `HealthHub-Project/src/config/limiaresSinaisVitais.ts`. Mude o número nas duas e **mantenha a `fonte` de cada limiar**: se o número mudar, a fonte tem de sustentá-lo (ou ser `null`, que é o caso sem fonte clínica). Rode os testes dos dois pacotes (item 5). Os limiares **não são validação clínica**; "atenção" e "crítico" são convenção do projeto.

## 4. Trocar o modelo de IA

- Chat clínico: constante `MODEL` em `HealthHub-BackEnd/src/modules/ai/infrastructure/groq-chat.provider.ts` (hoje `openai/gpt-oss-120b`). A transcrição usa `whisper-large-v3-turbo`, em `src/modules/ai/application/audio-transcription.service.ts`.
- Os textos legais citam o modelo: `HealthHub-Project/src/utils/gerarPDFPolitica.ts` (2 ocorrências). Atualize-os junto.
- Benchmark: o harness tem o próprio modelo fixo em `benchmark/harness/adapters/groq.ts`. Trocar o do sistema **não** altera os resultados já publicados em `benchmark/` (Tabela 2 do TCC): para comparar o novo modelo é preciso rodar o harness de novo (`benchmark/harness/README.md`) e não misturar com os CSVs existentes.

## 5. Rodar os testes

```bash
cd HealthHub-BackEnd && npm test && npm run build
cd HealthHub-Project && npm test && npm run build
```

Os dois usam Vitest e **não precisam de banco nem de chave da Groq**. Backend (`src/**/*.spec.ts`): regras de fila e alta, sinais vitais e métricas, alertas sem fonte, IA (provedor Groq simulado, CID-10, histórico, erro 429), validação dos DTOs, Swagger e rotas HTTP com autorização. Frontend (`src/**/*.spec.ts`): limiares e status de sinais vitais, pressão arterial, métricas, tratamento de erros da IA, nome provisório e textos legais. Não cobrem a interface no navegador; a verificação ponta a ponta fica em `evidencias_tcc/scripts_verificacao/README.md`.

## 6. Criar usuários de teste e pacientes de demonstração

```bash
cd HealthHub-BackEnd
npm run seed                  # 3 usuários (médico, enfermeiro, recepcionista); exige as SEED_*_SENHA no .env
npm run seed:demo-patients    # 10 pacientes fictícios com visitas e sinais vitais passados
```

`seed:demo-patients` (`src/database/seed-demo-patients.ts`) precisa das migrations aplicadas, **não cria usuários** e pode ser repetido: pula quem já existe, pelo CPF. Cada paciente entra já com alta (`ativo: false`), com 1 ou mais visitas antigas e sinais vitais datados em relação ao dia da execução, para aparecer no histórico e poder ser trazido de volta pela esteira.
