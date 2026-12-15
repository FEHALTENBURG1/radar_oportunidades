# Radar de oportunidades

Curadoria de **Fernanda Haltenburg**, pela marca **SETia** (saúde que aponta para o futuro).

Página com cursos, eventos, pós-graduação, hackathons, bolsas e chamadas em saúde pública, com destaque para tecnologia e dados, epidemiologia e vigilância, gestão hospitalar, inteligência em saúde e saúde e clima. Uma aba própria reúne as oportunidades em Saúde Única (endereço terminado em `#saude-unica`). Há itens para todos os níveis de formação; quando há exigência de titulação ou perfil, a observação começa com "Requisito".

Página publicada: https://fehaltenburg1.github.io/radar_oportunidades/

## Como citar

Primeira publicação: 5 de dezembro de 2026, neste repositório.

**ABNT (NBR 6023)**

HALTENBURG, Fernanda. **Radar de oportunidades**: cursos, eventos, pós-graduação e chamadas em saúde pública. Brasília: SETia, 2026. Disponível em: https://fehaltenburg1.github.io/radar_oportunidades/. Acesso em: dia mês ano.

**Vancouver**

Haltenburg F. Radar de oportunidades: cursos, eventos, pós-graduação e chamadas em saúde pública [Internet]. Brasília: SETia; 2026 [citado em dia mês ano]. Disponível em: https://fehaltenburg1.github.io/radar_oportunidades/

Ao reutilizar os dados, a estrutura ou o método deste radar em outro projeto, cite a fonte e indique a autoria de Fernanda Haltenburg. O arquivo `CITATION.cff` traz os mesmos dados em formato lido pelo GitHub (botão "Cite this repository").

## Cobertura

- Regiões locais: Brasília/DF, Rio de Janeiro/RJ e São Paulo/SP (município e estado), com seletor na própria página. O endereço terminado em `#rio` abre direto no Rio, e o terminado em `#sp`, em São Paulo.
- Itens nacionais, da América Latina, de países lusófonos e internacionais aparecem nas três regiões.
- Janela móvel de seis meses a partir da data de atualização. Também entram oportunidades com evento posterior cujo prazo de inscrição ou submissão caia dentro da janela.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `index.html` | Página autocontida: radar por prazo, filtros, busca e botão para adicionar à agenda (Google ou Outlook). |
| `radar.json` | Dados. Cada item traz título, tipo, organizador, áreas, modalidade, local, abrangência, datas, prazo, custo, link oficial, data de verificação, grau de confiança e observações. |

## Atualização

Uma tarefa agendada roda todos os dias às 5h13 (horário de Brasília). Ela remove o que venceu, confere novamente na página oficial os prazos próximos e os itens de confiança média, busca oportunidades novas em rodízio por tema e região e regrava o `radar.json`.

## Limitações

O rodapé da página descreve o método e os vieses conhecidos. Os principais são estes:

- A busca alcança só fontes indexadas. Listas de e-mail e grupos de mensagens ficam de fora.
- Muitos editais e congressos de 2027 ainda não têm data publicada.
- Parte das pós-graduações tem prazo estimado pelo ciclo anterior. Esses itens aparecem marcados com "confirmar na fonte".
- Sites que exigem login ou bloqueiam leitura automática não foram verificados.

Antes de se inscrever, confira sempre o edital ou a página oficial.
