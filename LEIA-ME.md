# Site Tu, porém (link do perfil)

Página única com a pregação completa de cada corte do @tuporem.cortes.

## Arquivos
- `index.html`: a página (visual e lógica).
- `dados.js`: as pregações, os links do YouTube e o calendário de cortes. **É o único arquivo que você edita no dia a dia.**
- `favicon.svg`: o ícone "Tu," da aba do navegador.

## Como o site se atualiza sozinho
No horário de cada Reels (horário de Brasília), a pregação daquele corte vira a **pregação de hoje** no topo, e a lista se reordena da mais recente para a mais antiga. As que ainda não tiveram corte aparecem em "Em breve". Não precisa publicar nada para isso acontecer.

Para ver como o site vai estar num dia futuro, abra com `?agora=`: `https://SEU-SITE.netlify.app/?agora=2027-01-15T19:00`

## Quando editar o `dados.js`
- **Uma pregação ganhou link próprio** (ex.: subiu no seu canal): preencha `"youtube": "CÓDIGO"` dela. O código é o que vem depois de `youtu.be/` ou de `watch?v=`.
- **Saber o pregador** das pregações em português que estão sem nome: preencha `"pregador"` (e `"igreja"`, se quiser).
- **O calendário mudou**: ajuste `data` e `hora` do corte em `CORTES`.
- **Calendário novo**: acrescente linhas em `CORTES` e, se for pregação nova, uma entrada em `PREGACOES` com o próximo número.

## Publicar: GitHub + Netlify (uma vez só)
1. No GitHub, crie um repositório novo (ex.: `tuporem-site`), pode ser privado.
2. Clique em **Add file > Upload files**, arraste `index.html`, `dados.js`, `favicon.svg` e este `LEIA-ME.md`, e clique em **Commit changes**.
3. Entre em app.netlify.com com a conta do GitHub. **Add new site > Import an existing project > GitHub** e escolha o repositório.
4. Deixe "Build command" vazio e "Publish directory" vazio (ou `.`). Clique em **Deploy**.
5. Em **Site configuration > Change site name**, troque o nome para algo como `tuporem` (o endereço fica `tuporem.netlify.app`).
6. Coloque esse endereço no link da bio do Instagram e na descrição do YouTube.

Depois disso, toda edição no `dados.js` pelo próprio GitHub (ícone de lápis > Commit changes) é publicada pelo Netlify em menos de um minuto.

## Link direto para uma pregação
Cada pregação tem endereço próprio: `tuporem.netlify.app/#pregacao-07`. Na página, o botão "Copiar link" de cada uma já copia esse endereço.
