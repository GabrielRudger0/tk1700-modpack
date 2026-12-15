# Atualizador do modpack

Os jogadores atualizam o modpack com o `AtualizadorModpack.exe` (instruções no pacote que acompanha o programa).
O código-fonte, os testes e a documentação ficam no repositório do servidor, na pasta `Atualizador/`.

## Lançar uma nova versão (mantenedor)
Depois de commitar e testar, dentro de um clone deste repositório:

```
.\lancar_versao.ps1 -Versao 1.1 -Notas "Mod X atualizado; Config Y corrigida"
```

- Use a **mesma numeração do servidor**: o atualizador avisa os jogadores quando servidor e modpack estão em versões diferentes.
- Para tirar um mod de todos os jogadores: apague-o do repositório **e** liste-o em `removidos.txt` (um caminho por linha, ex.: `mods/exemplo-1.0.jar`) no mesmo commit.
- `aviso.txt` (opcional): texto mostrado aos jogadores antes de aplicar a próxima versão.
- Nada que fica fora de `mods/`, `config/`, `defaultconfigs/`, `kubejs/` e `resourcepacks/` é enviado aos jogadores.
