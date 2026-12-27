# Nuvio ARM64 - compilação pessoal

Scripts para compilar uma versão portátil do [Nuvio Desktop](https://github.com/NuvioMedia/NuvioDesktop)
nativa para Windows ARM64. **Não é uma versão oficial** nem tem apoio da equipe do Nuvio.

O código do Nuvio não fica aqui: ele é baixado do repositório oficial durante a compilação.
A adaptação para ARM64 vem de [emmarrem/NuvioDesktop-Windows-ARM64](https://github.com/emmarrem/NuvioDesktop-Windows-ARM64),
versão `0.1.45-beta-arm64.1`.

## Diferenças em relação ao projeto de origem

- O programa não busca atualizações no repositório do projeto de origem.
- A memória da interface é limitada a 768 MB, para computadores com 4 GB de RAM.
- A compilação é só manual, gera apenas a versão portátil e não publica versões.
- As ações do GitHub estão fixadas em commits exatos.

## Como compilar

Em **Actions**, abra **Build Nuvio ARM64 (manual)** e clique em **Run workflow**.
O resultado fica disponível por três dias na página da execução.

## Licença

[GNU General Public License v3.0](LICENSE), a mesma do Nuvio Desktop.
