# Relatório acadêmico em LaTeX

A versão 0.21 incorpora o fechamento de PSP6 à concepção otimizada C2-O. O [PDF de entrega](Relatorio_Engenharia_Produto_Loucas.pdf) e main.pdf correspondem à compilação de main.tex.

A estrutura segue o relatório consolidado de 28/09 e a organização da disciplina no projeto: Introdução, Pré-Desenvolvimento, Projeto Informacional, Projeto Conceitual, Consideração Final, Referências e Anexos. O projeto mantém configuração tipográfica, quadros com fontes, diagramas funcionais e anexos técnicos. Os arquivos de edição ficam nas pastas secoes, figuras e quadros.

| Etapa | Resultado incorporado |
|---|---|
| Informacional | 44 necessidades, 23 requisitos dos clientes e 23 especificações-meta. O consolidado de 28/09 registra a base documental |
| Modelagem funcional | M1 selecionada na primeira Pugh (+7/0/−4), sete funções parciais, 21 elementares e sete complementares |
| Princípios | Dez casos TRIZ, incluindo T05 corrigido, e três combinações sobre 112 opções morfológicas |
| Arquitetura | MIM 28 × 12, seis módulos, oito interfaces e C07 transversal |
| Concepção | C2 selecionada em duas rodadas. C3 condicionada ao teste de inspeção e contenção |
| Otimização | C2-O, oito alterações DfX, lista preliminar de 26 itens, análise de valor e FMEA preliminar |
| Fechamento | Maquete 1:4 registrada no pitch de 02/12, plano de testes em TRL 2 e retorno econômico por rota |
| Preparação para produção | Lote piloto proposto, parâmetros de inspeção, recondicionamento e custos a medir |

As figuras da C2 vêm da apresentação revisada no commit 2fbb273. O corte e a ilustração volumétrica representam a configuração conceitual. O diagrama vetorial de estabilidade representa a hipótese analítica das sapatas A4. Os Anexos incluem a MIM completa e a lista de materiais. A [planilha operacional](../planilha/Planilha_PSP6_Grupo2_Loucas.xlsx) detalha os 23 estados de verificação, as hipóteses e os cálculos editáveis.

O relatório usa a bibliografia mapeada em [Fontes e Referências](../../docs/fontes-e-referencias.md) e as entregas identificadas na bibliografia. A estrutura foi conferida com o PDF consolidado de 28/09 e com o Relatório Final Revisado do Grupo 5, referência registrada no [histórico da revisão integrada](../logs-ajustes/2026-10-26-relatorio-integrado/registro-ajustes.md) e recuperada do commit cc16e18. Os slides das aulas 17 a 24 desse mesmo commit sustentam a conferência metodológica. A diagramação segue a configuração LaTeX da Equipe 2. O [acervo da equipe](../acervo-equipe/README.md) indexa os originais de princípios corrigidos, módulos e concepção. Os relatórios até a primeira Pugh e de modelagem funcional conservam seus recortes históricos.

## Pendências técnicas da C2-O

As verificações prioritárias tratam de compatibilidade do envelope e do ajuste por família, visibilidade e retenção em I8, repetibilidade em I6, força de partida no piso, estabilidade carregada e custo completo. A estimativa de reciclabilidade precisa de inventário de materiais, destinação do forro e cadeia de reciclagem. O relatório identifica as evidências e os critérios que ainda dependem de ensaio, cotação ou verificação dimensional.

## Compilação

Execute a partir desta pasta:

```bash
xelatex main.tex
bibtex main
xelatex main.tex
xelatex main.tex
```

O documento usa a classe `article` apenas como base técnica do LaTeX e uma configuração inspirada na ABNT: papel A4, margens 3 cm/2 cm, fonte Times New Roman 12 (TeX Gyre Termes quando Times New Roman não estiver disponível), espaçamento 1,5, parágrafo de 1,25 cm, seções numeradas, citações autor-data, legendas e indicação de fonte. A classe não define a estrutura do conteúdo; as fases seguem o relatório-base.

A pasta local `fontes/` é ignorada pelo Git. Quando disponíveis, arquivos locais de Times New Roman e Arial são utilizados para manter a prévia do editor; essas fontes não são distribuídas no repositório. Sem eles, a configuração procura as fontes instaladas e usa TeX Gyre Termes/Heros como alternativa.

Os nomes e as matrículas ficam no arquivo local ignorado `_inbox/privado/relatorio-autores.tex`. Sem esse arquivo, a capa exibe apenas “Equipe 2”. O PDF com a capa preenchida deve permanecer fora do repositório público.

Os trechos destacados como “Ponto a validar” indicam informações que devem ser confirmadas com a equipe ou em campo antes de serem tratadas como requisito.

---
