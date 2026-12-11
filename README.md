# Studio ON — executável Windows pelo Git (GitHub Actions)

Programa de automação de broadcast Studio ON RS2.8.10 empacotado com Electron.
O código da interface fica em `src/index.html` (versão atual do espaço Studio ON,
com VU estéreo abaixo do Piloto Automático e tempo restante zerado por padrão).

## Gerar o .exe pelo GitHub (recomendado)

1. Crie um repositório no GitHub (pode ser privado).
2. Envie (push) o conteúdo desta pasta para a branch `main` do repositório.
3. Abra a aba **Actions** do repositório: o fluxo
   **Build Studio ON (Windows .exe)** roda sozinho a cada push
   (ou clique em **Run workflow** para rodar na hora).
4. Quando terminar (ícone verde), abra a execução e baixe o artefato
   **Studio-ON-Windows** — dentro dele está o
   `Studio-ON-2.8.10-portable.exe`.
5. No Windows, é só executar o `.exe` (versão portátil, sem instalar).
   Na primeira vez o SmartScreen pode avisar que o app não é assinado:
   clique em **Mais informações > Executar assim mesmo**.

## Rodar / gerar no seu PC (Windows, com Node.js 20)

```powershell
npm install
npm start          # abre o Studio ON
npm run dist       # gera dist/Studio-ON-2.8.10-portable.exe
npm run dist:installer   # gera instalador NSIS em dist/
```

## Observações

- Microfone, pastas e arquivos locais são pedidos pelo próprio programa,
  como na versão web.
- O executável não é assinado digitalmente; para distribuir sem o aviso
  do SmartScreen seria necessário um certificado de assinatura de código.
