Projeto para o relatório sobre enumeração de subdomínios da cadeira de SISTEMAS OPERACIONAIS.

# Comparativo de Ferramentas de Enumeração de Subdomínios

Script em Bash que compara o desempenho do **Subfinder** e do **Assetfinder** na descoberta de subdomínios. Cada ferramenta é testada em dois cenários (um único domínio e uma lista de domínios), totalizando quatro ambientes de teste. Desenvolvido para o Projeto SO.

## Métricas avaliadas

Em todos os ambientes o script mede:

1. **Tempo de execução** da ferramenta (comando `time`)
2. **Quantidade total** de subdomínios encontrados
3. **Subdomínios válidos**: quantos respondem com status code `200`, verificados com o `httpx`
4. **Consumo de CPU e memória**, medido com o `pidstat` durante a execução

## Ambientes de teste

| Opção | Ferramenta | Entrada |
|---|---|---|
| 1 | Subfinder | Um domínio |
| 2 | Subfinder | Lista de domínios (arquivo com um domínio por linha) |
| 3 | Assetfinder | Um domínio |
| 4 | Assetfinder | Lista de domínios (arquivo com um domínio por linha) |
| 5 | | Sair |

## Pré-requisitos

- Linux com Bash
- [Subfinder](https://github.com/projectdiscovery/subfinder)
- [Assetfinder](https://github.com/tomnomnom/assetfinder)
- [httpx](https://github.com/projectdiscovery/httpx) (versão da ProjectDiscovery)
- `pidstat` (pacote `sysstat`) e `bc`

Instalação:

```bash
sudo apt install sysstat bc golang-go

go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
go install -v github.com/projectdiscovery/httpx/cmd/httpx@latest
go install github.com/tomnomnom/assetfinder@latest

# Adicione o diretório de binários do Go ao PATH, se necessário
export PATH=$PATH:$HOME/go/bin
```

> **Kali Linux:** o comando `httpx` pode ser o cliente HTTP em Python. A ferramenta da ProjectDiscovery está no pacote `httpx-toolkit` e seu binário se chama `httpx-toolkit`. Nesse caso, ajuste o nome do comando no script.

## Como usar

```bash
chmod +x script.sh
./script.sh
```

1. Escolha o ambiente (1 a 4).
2. Informe o domínio (por exemplo `exemplo.com`) ou o caminho do arquivo com a lista de domínios.
3. O script exibe as quatro métricas na tela.

## Arquivos gerados

Os resultados de cada ambiente ficam na pasta onde o script foi executado:

| Ambiente | Subdomínios encontrados | Subdomínios com status 200 |
|---|---|---|
| 1 | `subfinder_1.txt` | `subf1_200.txt` |
| 2 | `subfinder_2.txt` | `subf2_200.txt` |
| 3 | `assetfinder_1.txt` | `asset1_200.txt` |
| 4 | `assetfinder_2.txt` | `asset2_200.txt` |

Os arquivos temporários do `pidstat` são apagados ao final de cada teste.

## Como o script mede cada métrica

- **Tempo:** `time` sobre a execução da ferramenta, com a saída gravada em arquivo.
- **Quantidade:** `wc -l` no arquivo de saída.
- **Válidos:** `httpx -mc 200` sobre a lista encontrada.
- **CPU e memória:** a ferramenta é executada em segundo plano e o `pidstat` coleta amostras a cada 1 segundo. O script usa o maior valor de CPU e de memória registrado.

## Limitações conhecidas

- A medição de CPU e memória usa uma segunda execução da ferramenta, separada da medição de tempo. Por isso os resultados podem variar um pouco entre uma execução e outra.
- No ambiente 4, o `pidstat` acompanha o processo `xargs`, e não os processos do `assetfinder` que ele cria. O consumo medido ali tende a ficar abaixo do real.
- As colunas lidas da saída do `pidstat` dependem da versão do `sysstat`. Se CPU ou memória aparecerem vazias ou estranhas, confira o formato da saída.
- Execuções muito curtas podem terminar antes de o `pidstat` coletar a primeira amostra.

## Uso responsável

Use o script apenas em domínios que você possui ou para os quais tem autorização. O `httpx` envia requisições HTTP aos subdomínios descobertos.

## Autores

- José Ryann Ferreira de Brito - ([@RyannFB](https://github.com/RyannFB))
- Rodrigo Padilha - [rodrigoPadi](https://github.com/rodrigoPadi)
