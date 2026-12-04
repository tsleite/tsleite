<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Tiago Silva Leite — Site Reliability Engineer" width="100%">
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/tsleite35"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://medium.com/@tsleite35"><img src="https://img.shields.io/badge/Medium-1F2328?style=for-the-badge&logo=medium&logoColor=white" alt="Medium"></a>
  <a href="mailto:tsleite26@proton.me"><img src="https://img.shields.io/badge/E--mail-6D4AFF?style=for-the-badge&logo=protonmail&logoColor=white" alt="E-mail"></a>
  <a href="https://tsleite.github.io/mtsl/"><img src="https://img.shields.io/badge/mtsl-app-1a7f37?style=for-the-badge" alt="mtsl"></a>
</p>

## Sobre

Trabalho com monitoramento e confiabilidade de ambientes críticos. Meu foco é transformar métrica em decisão: alerta que chega para quem precisa agir, dashboard que responde uma pergunta e automação que corrige o problema antes de virar incidente. A meta é sempre a mesma — **reduzir MTTR** e deixar a operação previsível.

- **Observabilidade** de ambientes de missão crítica — métricas, alertas hierárquicos e dashboards acionáveis
- **Automação** de rotinas operacionais e correções proativas (self-healing) com Shell, Python e PowerShell
- **Integração via API** — Zabbix, Grafana, Microsoft Teams, Telegram e plataformas de nuvem/CDN
- **Engenharia de confiabilidade** — SLI, SLO, SLA e análise de incidentes
- **Administração e hardening** de Linux, Windows e FreeBSD

## Mais recente

<table>
  <tr>
    <td valign="top">
      <a href="https://github.com/tsleite/zabbix-grafana-mcp"><b>zabbix-grafana-mcp</b></a><br>
      <sub>Configs e notas para expor Zabbix 8.0 e Grafana a agentes LLM pelos MCP servers oficiais: token de privilégio mínimo, perfis só leitura e operador, TLS, AllowedIP, runbooks de triagem e um script que lista o que ficou exposto.</sub><br><br>
      <code>Zabbix 8.0</code> <code>Grafana</code> <code>MCP</code> <code>Hardening</code>
    </td>
  </tr>
</table>

## Projetos em destaque

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/tsleite/zabbix-weblogic-selfhealing"><img src="https://raw.githubusercontent.com/tsleite/zabbix-weblogic-selfhealing/main/docs/img/grafana_dashboard.png" alt="Dashboard Grafana do self-healing WebLogic" width="100%"></a><br>
      <a href="https://github.com/tsleite/zabbix-weblogic-selfhealing"><b>zabbix-weblogic-selfhealing</b></a><br>
      <sub>Self-healing para Oracle WebLogic: o Zabbix detecta instâncias travadas e reinicia via WLST, com trilha de auditoria e dashboard no Grafana. Recuperação de 20–40 min para cerca de 2 min.</sub><br><br>
      <code>Zabbix</code> <code>Python</code> <code>WebLogic</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/tsleite/zbx2teams"><img src="https://raw.githubusercontent.com/tsleite/zbx2teams/main/assets/cards-preview.svg" alt="Adaptive Cards do zbx2teams no Microsoft Teams" width="100%"></a><br>
      <a href="https://github.com/tsleite/zbx2teams"><b>zbx2teams</b></a><br>
      <sub>Alertas do Zabbix no Microsoft Teams via Adaptive Cards, com a cor de severidade fiel à do Zabbix Server. A cor comunica antes do texto.</sub><br><br>
      <code>Zabbix</code> <code>Microsoft Teams</code> <code>Shell</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/tsleite/zabbix-template-apache-airflow"><img src="https://raw.githubusercontent.com/tsleite/zabbix-template-apache-airflow/main/docs/img/architecture.png" alt="Arquitetura do monitoramento do Airflow pelo Zabbix" width="100%"></a><br>
      <a href="https://github.com/tsleite/zabbix-template-apache-airflow"><b>zabbix-template-apache-airflow</b></a><br>
      <sub>Monitoramento agentless do Apache Airflow pela REST API: descoberta de DAGs (LLD), health checks, triggers e dashboard no Grafana. Funciona com Cloud Composer, MWAA e Airflow 2.x.</sub><br><br>
      <code>Zabbix</code> <code>Grafana</code> <code>GCP</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/tsleite/zabbix-ansible-automation-platform"><img src="https://raw.githubusercontent.com/tsleite/zabbix-ansible-automation-platform/main/docs/img/grafana_dashboard.png" alt="Dashboard Grafana dos jobs do Ansible Automation Platform" width="100%"></a><br>
      <a href="https://github.com/tsleite/zabbix-ansible-automation-platform"><b>zabbix-ansible-automation-platform</b></a><br>
      <sub>Cada job do Red Hat Ansible Automation Platform vira evento no Zabbix, com o stdout completo do playbook quando algo falha.</sub><br><br>
      <code>Zabbix</code> <code>Python</code> <code>Grafana</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/tsleite/zbx2telegram"><img src="https://raw.githubusercontent.com/tsleite/zbx2telegram/main/assets/telegram-preview.svg" alt="Alertas do zbx2telegram no Telegram" width="100%"></a><br>
      <a href="https://github.com/tsleite/zbx2telegram"><b>zbx2telegram</b></a><br>
      <sub>Alertas do Zabbix no Telegram com media type webhook nativo, sem script: severidade por cor, menções, tópicos e botões diretos para o Zabbix.</sub><br><br>
      <code>Zabbix</code> <code>Telegram</code> <code>Webhook</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/tsleite/mtsl"><img src="https://raw.githubusercontent.com/tsleite/mtsl/main/apresentacao/mtsl-previa.jpg" alt="Prévia do mtsl" width="100%"></a><br>
      <a href="https://github.com/tsleite/mtsl"><b>mtsl</b></a><br>
      <sub>Terminal, área de trabalho remota, SFTP, banco de dados, APIs e cofre de senhas numa janela só. Gratuito para Windows 10 e 11, sem conta e sem telemetria.</sub><br><br>
      <code>Windows</code> <code>SSH</code> <code>RDP</code> <code>SFTP</code>
    </td>
  </tr>
</table>

<sub>Imagens dos repositórios com dados fictícios ou sanitizados.</sub>

## Artigos recentes

<!-- BLOG-POST-LIST:START -->
- [MCP no Zabbix 8.0 e no Grafana: o que vem liberado por padrão e como eu fecharia antes de usar](https://medium.com/@tsleite35/mcp-no-zabbix-8-0-e-no-grafana-o-que-vem-liberado-por-padr%C3%A3o-e-como-eu-fecharia-antes-de-usar-cb63205f04f4?source=rss-43ccafa4bbca------2)
- [Monitorando Apache Airflow no Google Cloud com Zabbix: um case real na CERC](https://medium.com/@tsleite35/monitorando-apache-airflow-no-google-cloud-com-zabbix-um-case-real-na-cerc-36513a5b81ac?source=rss-43ccafa4bbca------2)
- [Observabilidade: Integração CDN Akamai e Zabbix](https://medium.com/@tsleite35/observabilidade-integra%C3%A7%C3%A3o-cdn-akamai-e-zabbix-d4337b26d689?source=rss-43ccafa4bbca------2)
- [Self-Healing na prática: restart automático de instâncias Oracle WebLogic com Zabbix](https://medium.com/@tsleite35/self-healing-na-pr%C3%A1tica-restart-autom%C3%A1tico-de-inst%C3%A2ncias-oracle-weblogic-com-zabbix-f7a16fbcf916?source=rss-43ccafa4bbca------2)
- [Monitorando o Red Hat Ansible Automation Platform com Zabbix: uma integração real, em produção](https://medium.com/@tsleite35/monitorando-o-red-hat-ansible-automation-platform-com-zabbix-uma-integra%C3%A7%C3%A3o-real-em-produ%C3%A7%C3%A3o-058cd1cb963a?source=rss-43ccafa4bbca------2)
<!-- BLOG-POST-LIST:END -->

<sub>➜ <a href="https://medium.com/@tsleite35">Todos os artigos no Medium</a></sub>

## Stack

<table>
  <tr>
    <td><sub><b>Observabilidade</b></sub></td>
    <td>
      <img src="https://www.vectorlogo.zone/logos/zabbix/zabbix-icon.svg" width="36" height="36" title="Zabbix" alt="Zabbix">&nbsp;
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/grafana/grafana-original.svg" width="36" height="36" title="Grafana" alt="Grafana">&nbsp;
      <img src="https://www.vectorlogo.zone/logos/elastic/elastic-icon.svg" width="36" height="36" title="Elastic Stack" alt="Elastic Stack">&nbsp;
      <img src="https://cdn.simpleicons.org/datadog/7B4FD1" width="36" height="36" title="Datadog" alt="Datadog">
    </td>
  </tr>
  <tr>
    <td><sub><b>Automação</b></sub></td>
    <td>
      <img src="https://cdn.simpleicons.org/gnubash/4EAA25" width="36" height="36" title="Shell Script" alt="Shell Script">&nbsp;
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="36" height="36" title="Python" alt="Python">&nbsp;
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/powershell/powershell-original.svg" width="36" height="36" title="PowerShell" alt="PowerShell">&nbsp;
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" width="36" height="36" title="Git" alt="Git">
    </td>
  </tr>
  <tr>
    <td><sub><b>Infraestrutura</b></sub></td>
    <td>
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linux/linux-original.svg" width="36" height="36" title="Linux" alt="Linux">&nbsp;
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rockylinux/rockylinux-original.svg" width="36" height="36" title="Rocky Linux" alt="Rocky Linux">&nbsp;
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/windows11/windows11-original.svg" width="36" height="36" title="Windows" alt="Windows">&nbsp;
      <img src="https://www.vectorlogo.zone/logos/freebsd/freebsd-icon.svg" width="36" height="36" title="FreeBSD" alt="FreeBSD">&nbsp;
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" width="36" height="36" title="Docker" alt="Docker">&nbsp;
      <img src="https://cdn.simpleicons.org/nginx/009639" width="36" height="36" title="Nginx" alt="Nginx">&nbsp;
      <img src="https://cdn.simpleicons.org/mysql/4479A1" width="36" height="36" title="MySQL" alt="MySQL">
    </td>
  </tr>
</table>
