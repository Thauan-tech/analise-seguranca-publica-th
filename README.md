# analise-seguranca-publica-th
Análise de dados da segurança pública brasileira utilizando Python.  Este repositório reúne estudos sobre indicadores criminais e vitimização em diferentes estados e no âmbito nacional. O projeto foca em extrair insights através de análise exploratória (EDA), limpeza de dados e visualizações com Pandas e Matplotlib.


Resumo dos Insights Analíticos
1. Análise de Apreensão de Drogas (Eficiência Logística)
Insight: O estado do Paraná liderou o volume de apreensões em 2025, totalizando 566.314 kg.

Comentário Técnico: Este dado evidencia o papel estratégico do Paraná como corredor logístico fronteiriço. O alto volume de apreensões pode ser interpretado como um indicador de eficiência na fiscalização rodoviária e interagências, visto que o estado é uma das principais portas de entrada para o escoamento de ilícitos para o restante do país e portos.

2. Dinâmica de Pessoas Desaparecidas em SC
Insight: "Pessoa Localizada" superou o registro de "Pessoa Desaparecida".

Refinamento: Observou-se um volume significativo de localizações que supera o de novos registros de desaparecimento. Isso sugere uma alta taxa de resolutividade das forças de segurança de SC, mas também aponta para uma demanda reprimida ou represamento de casos de anos anteriores que estão sendo solucionados agora. Indica uma gestão de dados eficiente na baixa de protocolos.

3. Qualidade dos Dados e Governança (Gargalo Identificado)
Insight: Taxa de 77,41% de registros sem a identificação do município.

Crítica Técnica: Este cenário revela uma fragilidade na granularidade dos dados primários. A ausência da geolocalização inviabiliza o desenvolvimento de políticas públicas de precisão (segurança baseada em evidências). Recomenda-se a implementação de travas de preenchimento obrigatório nos sistemas de Registro de Ocorrência (SADE/SISP) para reduzir o erro humano e a subnotificação geográfica.

4. Análise de Criminalidade Violenta (Taxa 100k)
Ceará e Pernambuco: A liderança desses estados no ranking de vitimização por 100 mil habitantes aponta para uma crise de segurança pública multifatorial. Tecnicamente, isso reflete a instabilidade no controle territorial, frequentemente ligada a disputas de facções pelo mercado de varejo de drogas e controle de rotas, exacerbada por defasagem nos efetivos policiais ou baixa integração de inteligência.

SC e SP: Apresentaram os menores índices proporcionais.

Comentário Técnico: Estes estados demonstram maior maturidade institucional. Em SC, os baixos índices podem ser atribuídos a indicadores socioeconômicos favoráveis somados a uma polícia de forte presença comunitária e tecnológica. Em SP, o controle de indicadores de homicídios reflete políticas de longo prazo focadas em inteligência e centralização de dados.
