<p align="center">
  <img src="docs/logo.png" width="120" alt="EldenToolBox">
</p>

<h1 align="center">EldenToolBox</h1>

<p align="center">
  Editor de saves do <b>Elden Ring</b> para <b>PC (Steam)</b> e <b>PS5</b>.<br>
  Veja seus personagens, edite o inventário e importe e exporte personagens de um save para outro.
</p>

<p align="center">
  <a href="https://github.com/ajcorrea/EldenToolBox/releases"><b>⬇ Baixar a versão mais recente</b></a>
  ·
  <a href="#english">English</a>
</p>

---

<p align="center">
  <img src="docs/telas/inventario.png" width="860" alt="Inventário">
</p>

## O que ele faz

- **Abre saves do PC e do PS5.** `ER0000.sl2` (Steam) e `memory.dat` (PS5, já decriptado).
- **Mostra todos os personagens** do save: nome, classe, nível, horas jogadas.
- **Status completo do personagem.**
  - HP, FP e Stamina.
  - Atributos (Vitalidade, Mente, Fortitude, Força, Destreza, Inteligência, Fé e Arcano).
  - Runas e equipamento.
- **Inventário e baú editáveis.**
  - Muda a quantidade com dois cliques na linha, sempre dentro do limite do próprio jogo.
  - Adiciona consumíveis, materiais, runas e talismãs. A busca é por nome ou código, em todos os itens do jogo.
  - Move itens entre a bolsa e o baú.
  - Remove itens.
  - Frascos Crimson e Cerulean somam no máximo 14, como no jogo.
- **Validação item a item.**
  - O app lê as regras do próprio jogo: se o item pode ir para o baú e se pode ser descartado.
  - Frascos, itens-chave e itens equipados ficam bloqueados, com o motivo na tela.
- **Mostra o que mudou.**
  - Cada linha alterada fica destacada com o valor de antes e um botão de desfazer.
  - Cada aba mostra quantas alterações tem.
- **Importa personagens** de outro save, vários de uma vez, para um slot vazio ou por cima de um existente. Funciona entre PC e PS5 nas duas direções.
- **Converte o save** de PS5 para PC e de PC para PS5.
- **Guarda backup.** Um backup é feito ao abrir e outro antes de gravar, e o arquivo gravado é conferido.
- **Imagens de todos os itens**, que funcionam offline depois do primeiro download.
- **Português (Brasil) e English.**
- **Atualização automática**: o app avisa quando sai uma versão nova.

## Telas

| Início | Saves |
|---|---|
| <img src="docs/telas/inicio.png" alt="Início"> | <img src="docs/telas/saves.png" alt="Saves"> |

| Personagem | Inventário |
|---|---|
| <img src="docs/telas/personagem.png" alt="Personagem"> | <img src="docs/telas/inventario.png" alt="Inventário"> |

| Importar personagem | Ajustes |
|---|---|
| <img src="docs/telas/importar.png" alt="Importar personagem"> | <img src="docs/telas/ajustes.png" alt="Ajustes"> |

## Como usar

1. Baixe o `EldenToolBox.exe` na página de [Releases](https://github.com/ajcorrea/EldenToolBox/releases).
2. Abra o app e clique em **Abrir save**, ou arraste o arquivo para a janela.
   - **PC (Steam):** `%APPDATA%\EldenRing\<seu id>\ER0000.sl2`
   - **PS5:** o `memory.dat` exportado e decriptado do seu save.
3. Escolha o personagem e edite.
4. Clique em **Salvar**. O botão fica tracejado quando há alterações. Escolha o formato (PC ou PS5) e onde gravar. **Guardar backup** já vem marcado.
5. No PS5, leve o `memory.dat` gerado de volta para o console pelo mesmo caminho que você usou para exportar.

Na primeira execução, o app baixa o **pacote de imagens** (~44 MB) e guarda em `%LOCALAPPDATA%\EldenToolBox\imagens`. Depois disso, as imagens funcionam sem internet.

## Requisitos

- Windows 10 (versão 1903 ou mais nova) ou Windows 11, 64 bits
- Nada para instalar: é um único `.exe`, sem DLLs separadas. Ele usa o .NET Framework 4.8, que já faz parte do próprio Windows

## Segurança do seu save

- O app **nunca altera o arquivo original sem backup**. Ele guarda uma cópia ao abrir, em `%APPDATA%\EldenToolBox\backups`, e outra antes de substituir um arquivo.
- Toda edição respeita os limites do jogo: quantidade máxima por item, o que pode ir para o baú e o que pode ser descartado.
- **Recomendação:** antes de usar um save editado no seu save principal, carregue o save editado no jogo e confira.
- **Modo online:** itens ou quantidades fora do normal podem chamar atenção. Na dúvida, jogue offline com o save editado.

## Conferir o download

Cada release traz um `SHA256SUMS.txt`. No PowerShell:

```powershell
Get-FileHash .\EldenToolBox.exe -Algorithm SHA256
```

O valor tem que ser igual ao do arquivo `SHA256SUMS.txt`.

## Perguntas

**O Windows SmartScreen avisou sobre o arquivo.** Isso acontece com programas novos que não são assinados. Clique em *Mais informações* e depois em *Executar assim mesmo*. Se quiser, confira o SHA256 antes.

**Funciona com a DLC Shadow of the Erdtree?** Sim, os itens da DLC estão na base. A edição das bênçãos da DLC (Benção da Umbrarvore e Cinzas Espirituais Reverenciadas) ainda não está disponível.

**Dá para adicionar armas e armaduras?** Ainda não. Isso está previsto para uma próxima versão, depois de testes no jogo.

---

<a id="english"></a>

## English

**EldenToolBox** is an Elden Ring save editor for **PC (Steam)** and **PS5**.

- Opens `ER0000.sl2` (Steam) and decrypted `memory.dat` (PS5).
- Full character status, editable inventory and storage chest, always within the game's own limits.
- Add consumables, materials, runes and talismans. Move items between inventory and chest, and remove items. Every item is validated against the game's own rules.
- Changed rows are highlighted and can be undone.
- Import several characters from another save, PC ↔ PS5, and convert saves between platforms.
- A backup is kept when opening and before saving.
- Item images work offline after the first download.
- Portuguese (Brazil) and English, with automatic updates.

Download `EldenToolBox.exe` from [Releases](https://github.com/ajcorrea/EldenToolBox/releases). Single `.exe`, nothing else to install (uses the .NET Framework 4.8 built into Windows 10 1903+ and Windows 11).

Before using an edited save on your main save, load it in the game and check it. If in doubt, play offline with an edited save.

---

## Créditos

**ajcorrea** - ajcorrea@gmail.com

Imagens dos itens: [Elden Ring Wiki (Fextralife)](https://eldenring.wiki.fextralife.com) e [Elden Ring Wiki (Fandom)](https://eldenring.fandom.com).

Elden Ring é marca da FromSoftware e da Bandai Namco. Este projeto não tem ligação com elas.
