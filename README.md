# etl-sincronizacao-funcionarios
Pipeline ETL com Python e Power Automate para sincronizar automaticamente funcionários ativos entre PostgreSQL e SharePoint
# Pipeline ETL: Sincronização Automática de Funcionários 🚀

## 📌 Visão Geral
Este projeto consiste em um pipeline ETL (Extract, Transform, Load) desenvolvido para resolver um desafio real de gestão de dados na indústria: a defasagem na base de colaboradores dos aplicativos corporativos (Power Apps) devido ao alto volume diário de admissões, demissões e transferências de setor.

A arquitetura automatiza a extração da base de funcionários ativos de um banco de dados relacional (PostgreSQL) e a sincroniza com uma lista do SharePoint Online, contornando limitações corporativas de conexão e restrições de *timeout* de APIs.

## 🛠️ Arquitetura e Tecnologias Utilizadas
* **Banco de Dados Oficial:** PostgreSQL (Sistema Sênior)
* **Extração e Transformação:** Python (`pandas`, `psycopg2`, `openpyxl`)
* **Armazenamento Intermediário:** Excel via OneDrive
* **Orquestração e Carga:** Power Automate Cloud
* **Destino Final:** SharePoint Online (Base para os aplicativos corporativos)
* <img width="842" height="647" alt="image" src="https://github.com/user-attachments/assets/fb1ccea3-fc85-4cd5-8566-eee17f1993ed" />


## ⚙️ O Fluxo de Dados

| Fase | Tecnologia | Descrição do Processo |
| :--- | :--- | :--- |
| **Extract** | Python + psycopg2 | Conexão ao banco relacional para extrair a *view* de funcionários ativos, filtrando filiais e status operacional. |
| **Transform** | Python + Pandas | Limpeza de nulos, tipagem de campos (matrículas forçadas como texto para evitar quebras) e divisão da base completa em múltiplos blocos. |
| **Load** | Power Automate | Leitura das tabelas temporárias e execução de rotinas de *Upsert* (Criar ou Atualizar) diretamente na lista do SharePoint. |

## 💡 Resolução de Gargalos Técnicos (O "Pulo do Gato")
O Power Automate não permitia conexão direta ao banco de dados devido a políticas rígidas de autenticação da TI. A alternativa de exportar tudo para o SharePoint de uma só vez também falhava: processar mais de 2.700 registros simultaneamente gerava *timeout* (limite de 30 minutos na ação "Aplicar a cada") e erro 429 de *throttling* da API.

**A Solução de Engenharia:** 
O script em Python foi programado para atuar como intermediário dinâmico, fatiando o *DataFrame* completo em abas contendo no máximo 700 linhas dentro de um Excel no OneDrive. O Power Automate então lê e processa cada bloco de 700 de forma sequencial (durando em média de 3 a 17 minutos por aba). Isso extinguiu o erro de tempo limite e garantiu 100% de taxa de sucesso na sincronização.

## 🚀 Resultados Alcançados
* **Eliminação total** do retrabalho de conferência manual de matrículas.
* Operação de Segurança do Trabalho e Meio Ambiente 100% autônoma na gestão dos seus dados.
* Maior confiabilidade nos registros funcionais consumidos pelos aplicativos da área.

---
**🔒 Nota de Segurança:** O script `exportar_funcionarios.py` disponibilizado neste repositório foi sanitizado. As credenciais do dicionário `DB_CONFIG` e os diretórios de rede reais foram removidos e substituídos por variáveis genéricas para proteger a infraestrutura corporativa da empresa.
