# ToolsOfAzure
Tools of azure about monitoring, and view health of service.
## Azure Monitor

É a plataforma central de monitoramento do Azure. Coleta automaticamente métricas, logs e traces de qualquer recurso Azure, servidores on-premises via Arc e outras nuvens. Tudo que roda no Azure gera dados de monitoramento — o Azure Monitor é quem coleta, armazena e permite visualizar e agir sobre esses dados.

Trabalha com dois tipos principais de dados. As **métricas** são valores numéricos coletados em intervalos regulares — CPU, memória, latência, requisições por segundo. Os **logs** são registros detalhados de eventos, erros e operações, armazenados no Log Analytics Workspace e consultados via KQL.

Sobre ele são construídos alertas, dashboards, workbooks e integrações com automação. Quando uma condição é atingida — CPU acima de 90%, falha de autenticação, erro 500 em aplicação — o sistema de alertas dispara um Action Group que pode enviar email, SMS, acionar um webhook ou executar um runbook automaticamente.

---

## Azure Advisor

É o **consultor de boas práticas** do Azure. Analisa continuamente a configuração e o uso dos seus recursos e gera recomendações personalizadas em cinco categorias: confiabilidade, segurança, desempenho, excelência operacional e custo.

Na prática ele aponta coisas como VMs sem backup configurado, discos não utilizados gerando custo, recursos sem redundância, configurações de segurança ausentes e oportunidades de redimensionar recursos superdimensionados. Cada recomendação tem uma prioridade (alta, média, baixa) e um link direto para corrigir o problema. Não monitora em tempo real — ele analisa o estado atual e sugere melhorias.

---

## Azure Service Health

Monitora a **saúde da própria plataforma Azure**, não dos seus recursos. Informa em tempo real sobre três tipos de eventos: incidentes ativos que estão afetando serviços Azure nas regiões que você usa, manutenções planejadas que podem impactar seus recursos, e avisos de saúde como mudanças de funcionalidades ou aposentadoria de serviços.

Você configura alertas para ser notificado assim que um evento afeta os serviços e regiões do seu ambiente. A diferença fundamental em relação ao Azure Monitor é que o Monitor olha para os seus recursos, enquanto o Service Health olha para a infraestrutura da Microsoft que sustenta esses recursos.
