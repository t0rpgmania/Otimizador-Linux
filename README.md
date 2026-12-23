# Otimizador-Linux
Painel interativo e portatil para otimizar MX Linux (CPU, GPU, zRAM e swapfile)

====
# Otimizador-Linux

Um painel interativo e portátil em Bash feito para **MX Linux (SysVinit / XFCE)** que reúne, em um único menu no terminal, ajustes práticos para extrair mais estabilidade e fluidez em hardware modesto — sem precisar ficar decorando comandos.

---

## Como ele funciona
Em vez de aplicar "fórmulas mágicas" escondidas no sistema, o otimizador organiza tudo em opções reversíveis dentro de um menu `[0-9]`:

- **Prepara o PC antes de jogar ou gravar (`[1]` e `[2]`):** desativa o compositor do XFCE para poupar VRAM, sobe o governador da CPU para `performance`, ajusta placas `amdgpu` para `high` e encerra processos presos em segundo plano.
- **Gerencia a memória em camadas (`[4]`):** configura **zRAM (`lz4` / `zstd`)** junto com **`/swapfile`** (4 GB, 8 GB, 16 GB ou valor personalizado), desativando o `zswap` e limpando arquivos `sysctl` conflitantes para evitar duplicação.
- **Limpa sem quebrar seu uso (`[3]`):** remove miniaturas e processos zumbis, mas pergunta `[s/N]` antes de mexer no cache do Firefox, no cache de shaders do Mesa ou no `drop_caches`.
- **Mostra o que está acontecendo (`[5]`):** exibe uso de RAM, zRAM, swap, governadores da CPU, GPU (`amdgpu`), temperaturas (`sensors`), ferramentas gaming detectadas (`gamemoded`, `mangohud`, `gamescope`) e espaço livre nos discos.
- **Tudo pode ser desfeito (`[6]` e `[8]`):** restaura o sistema ao padrão dinâmico (`ondemand`/`schedutil`, GPU em `auto`, compositor XFCE ativo e `sysctl` original) ou remove os atalhos e scripts se não quiser mais usar.

---

## Como lançar e usar
Você pode abrir o otimizador de duas formas:

### 1. Pelo atalho portátil (`otimizador.desktop`)
1. Coloque o script e o arquivo `otimizador.desktop` **na mesma pasta**.
2. Confira se o nome do arquivo `.sh` bate com o que está na linha `Exec=` do `otimizador.desktop` (por padrão, `otimizador-mx-pro.sh`).
3. Dê permissão de execução aos dois arquivos (pelo menu *Propriedades → Permissões* no Thunar ou pelo terminal):
   ```bash
   chmod +x otimizador-mx-pro.sh otimizador.desktop
