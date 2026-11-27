# GEI Versão 18 (em desenvolvimento): 
- Planos de manutenção e respetivas ordens
- Permitir ao administrador reatribuir a avaria a outro técnico com notificação automática por e-mail.
- Chat: possibilidade de criar grupos de utilizadores
- Comparar lado a lado as especificações técnicas de dois ou mais equipamentos
- Definição dos dados da Instituição / Base de Dados
- Registo das tomadas de rede de cada sala
- Feedback do autor da avaria relativo à reparação

  
# GEI Versão 17 (maio 2026): Testar em: https://gei.miguelarpereira.pt/    
- dashboard: Visão geral dos equipamentos e manutenção (atualização automática)
- visualização do estado de cada avaria
- cópia e restauro da base de dados
- política de retenção de utilizadores
- Qrcodes dos equipamentos para reportar avaria
- relatório de equipamento por idade
- planta das salas
- modo escuro
- auditoria (logs)
- chat: melhoramento gráfico
- melhoramento no envio de emails
- outros melhoramentos gráficos
- optimizações gerais
- formulário de contato (melhorias, erros, dúvidas, ...)


# GEI Versão 16 (maio 2025):  
- melhoramento aspeto gráfico
- otimizações e correções gerais

Ver ficheiro: Instruções_criar Base de Dados e configurações na aplicação.pdf


# GEI Versão 15 (março 2025): 
- tabela "equipamento": novos campos adicionados "ratointerface" e "tecladointerface"
- possibilidade de ver o número de ratos e teclados por interface de ligação (total e por sala)
- optimizações e correções gerais


# GEI Versão 14 (janeiro 2025):
- tabela "utilizadores": novo campo adicionado "dataalteracaopass"
- tabela "settings": novos campo adicionado "tempoduracaopass"
 - possibilidade de definir o nº de dias de duração da password dos utilizadores
 - optimizações e correções gerais
 - atualização do manual de utilização


# GEI Versão 12 (outubro 2024): 
- possibilidade de autenticação com código da instituição (além do email e da password).
- optimizações e correções gerais

  Consultas os ficheiros:
          * Instruções_criar BD e configurações.pdf
          * Configuração na Conta Google para app de terceiros.pdf
  

# GEI Versão 11 (outubro 2023):
- adaptação da aplicação para a utilização de outras instituições que não escolas.
- optimizações e correções gerais

Consultar ficheiro "configurações_GEI.pdf" e "Configuração na Conta Google para app de terceiros.pdf"


# GEI Versão 10 (junho 2023):
- possibilidade de adicionar outros equipamentos que não sejam informáticos >> (separador equipamentos).
- adição de nova tabela: outro_equipamento (ficheiro: outro_equipamento.sql).

  Consultar ficheiro "configurações_GEI.pdf" e "Configuração na Conta Google para app de terceiros.pdf"


# GEI (versão 9.8: maio 2023):
  - otimizações e correções gerais.
  
Consultar ficheiro "configurações_GEI.pdf" e "Configuração na Conta Google para app de terceiros.pdf"

# GEI (versão 9.7: maio 2023):
  - possibilidade de exportar os dados para formato CSV (utilizadores, tipos de equipamento, salas, equipamentos, tipos de manutenção, tarefas a realizar) >> (separador configurações).
  
Consultar ficheiro "configurações_GEI.pdf" e "Configuração na Conta Google para app de terceiros.pdf"

# GEI (versão 9.6: março 2023):
  - suporte aos equipamentos da escola digital (separador equipamentos e separador avarias).
  - para os equipamento da escola digital envio de email ao fornecedor com a descrição da avaria.
  - adição de novos campos na tabela "equipamento" e tabela "escolas" (ver ficheiro alteraçoes BD.txt).
 
Consultar ficheiro "configurações_GEI.pdf" e "Configuração na Conta Google para app de terceiros.pdf"

# GEI (versão 9.5: fevereiro 2023):
   - configuração das definições do email para envio de alertas (separador configurações).
   - configuração do tempo de sessão ativa do utilizador (separador configurações).
   - adição da tabela "settings" (ficheiro settings.sql).
 
Consultar ficheiro "configurações_GEI.pdf" e "Configuração na Conta Google para app de terceiros.pdf"

# GEI (versão 9.4: janeiro 2023):
  - após a introdução de uma avaria, os administradores/reparadores recebem email de aviso.
  - possibilidade do administrador enviar email (com dados de uma dada avaria) para um reparador à escolha.
  - optimizações e correções gerais.

Consultar ficheiro "configurações_GEI.pdf"
  

# GEI (versão 9.3: novembro 2022):
- optimizações e correções gerais.

Consultar ficheiro "configurações_GEI.pdf"


# GEI (versão 9.2: outubro 2022):
- adição da tabela "tipos manutenção".
- separador configurações: tipos de manutenção.
- melhoramento do separador manutenções: inserir manutenção da sala.
- melhoramento do separador manutenções: sala entre datas.

Consultar ficheiro "configurações_GEI.pdf"


# GEI (versão 9.1: julho 2022):
- adição do campo "observações" tabela "Equipamento".
- optimizações e correções gerais.

Consultar ficheiro "configurações_GEI.pdf"

# GEI (versão 9.0: junho 2022):
- possibilidade de requisição de material (separador equipamentos).
- possibilidade de um equipamento mudar de sala.
- alteração da tabela "salas" (adição de um novo campo).
- adição de novas tabelas "requisicao" e "equip_requisitado".
- novo tipo de utilizadores: funcionário.
- melhoramento do aspeto gráfico.
- optimizações e correções gerais.

Consultar ficheiro "configurações_GEI.pdf"

# GEI (versão 8.0: maio 2022):
- visualização das últimas 5 avarias registadas (separador avarias/reparações).
- optimizações e correções gerais.

Consultar ficheiro "configurações_GEI.pdf"

# GEI (versão 7.0: abril 2022):
- criação de etiquetas e código de barras dos equipamentos (separador equipamento).
- adição de novas listagens: quantidade por sala do tipo e nº de avarias por tipo equipamento (separador listagens)
- optimizações e correções gerais.

Consultar ficheiro "configurações_GEI.pdf"

# GEI (versão 6.0: março 2022):
- separador configurações: adição da opção tarefas a realizar.
- adição da tabela "tarefas" na base de dados.
- melhoramento do separador manutenção.

Consultar ficheiro "configurações_GEI.pdf"

# GEI (versão 5.0: março 2022):
- possibilidade de suportar várias escolas do agrupamento.
- optimização e restruturação da base de dados.
- melhoramento em todos os separadores.

Consultar ficheiro "configurações_GEI.pdf"

# GEI (versão 4.0 fevereiro 2022)
  - melhoramento da inserção de avarias.
  - melhoramento do separador utilizadores (novo tipo: reparador).
  - indicação se o utilizador tem ou não mensagens no chat.
  
Consultar ficheiro "configurações_GEI.pdf"


# GEI (versão 3.0 - dezembro 2021) 
  - melhoramento da listagem de utilizadores.
  - separador configurações: importação de tipos de equipamento.
  - separador avarias/reparações (inserir avaria): possibilidade de inserir um vídeo da avaria.
  - adição do campo vídeo na tabela "avaria_reparação".
  
 Consultar ficheiro "configurações_GEI.pdf"


# GEI (versão 2.0 - julho 2021)
- inventário preciso de todos os equipamentos informáticos.
- todas as características de cada equipamento são armazenadas numa base de dados.
- gestão e histórico das ações de avaria/reparações e tarefas de manutenção.
- registo das avarias dos utilizadores.
- listagens e estatísticas.
- importação e exportação de dados. 
- chat entre os utilizadores.

Consultar ficheiro "configurações_GEI.pdf"
