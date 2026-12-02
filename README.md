# Tempest MCP

Exercício em Python com um servidor **MCP (Model Context Protocol)** para consultar o estado de uma frota fictícia e alterar a velocidade-alvo de um navio. O ponto do projeto é experimentar duas garantias ao aplicar uma ação: **não fazer a mesma alteração duas vezes quando uma solicitação é reenviada** e **não sobrescrever um estado que mudou desde a última consulta**.

O repositório mantém o fluxo de Navegador e Revisor do [MultiGen Tempestade](https://github.com/isjoaovictor/MultiGen_tempestade). O [servidor FastMCP](mcp_server.py) é executado separadamente: o grafo ainda não chama as ferramentas MCP.

## Ferramentas

| Ferramenta | O que faz |
| --- | --- |
| `get_fleet_state()` | Retorna o estado atual de cada navio, incluindo `state_version`, a versão do registro. |
| `set_speed(ship_id, speed_kn, expected_state_version, idempotency_key)` | Altera a velocidade-alvo se o navio existir e a versão esperada for a atual. Uma aplicação bem-sucedida incrementa a versão. |

**Exemplo:** no [cenário inicial](src/dados/situacao_tempestade.json), `S1-FAROL` está na versão 1, com velocidade-alvo de 14 nós. Enviar uma mudança para 12 nós com versão esperada 1 e chave `farol-1` altera o estado para a versão 2. Repetir a mesma solicitação com a mesma chave devolve o resultado anterior com `duplicate: true`, sem nova alteração. Usar a mesma chave com parâmetros diferentes retorna `IDEMPOTENCY_KEY_REUSED`. Uma nova chave com a versão antiga retorna `STATE_VERSION_CONFLICT`.

O estado e os resultados das alterações bem-sucedidas ficam em memória e são reiniciados junto com o servidor. As regras de navegação devem ser verificadas antes da chamada: o servidor controla versão e repetição, mas não valida o limite de velocidade em tempestade.

## Rodar o servidor localmente

Na versão publicada, rodar o `mcp_server.py` diretamente da raiz não encontra o JSON: o caminho do código espera um diretório `dados` um nível acima da pasta do script. Para experimentar sem alterar o arquivo original, execute uma cópia local a partir de `src/mcp-server/`, ao lado da pasta `src/dados/`.

Exemplo no PowerShell com Python 3.11 ou mais recente:

```powershell
git clone https://github.com/isjoaovictor/Tempest_MCP.git
cd Tempest_MCP
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install fastmcp
Copy-Item .\mcp_server.py .\src\mcp-server\tempest_local.py
python .\src\mcp-server\tempest_local.py
```

O servidor escuta por HTTP em `127.0.0.1:8000`. Use um [cliente compatível com MCP](https://gofastmcp.com/) para listar e chamar as ferramentas. Não é necessário configurar um modelo de IA para usar o servidor isolado. Para executar a simulação com agentes no terminal, consulte o [guia do fluxo compartilhado](src/README.MD).
