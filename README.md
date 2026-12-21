# Bekbolat Umenov

**Data Analyst | AI Solutions & Data Products**

Astana, Kazakhstan (UTC+5) · Remote worldwide · Open to relocation with visa sponsorship

[Portfolio](https://bekbolatumenov.github.io/) · [Request CV in English](mailto:bekbolat.umenov@gmail.com?subject=CV%20request%20in%20English&body=Hi%20Bekbolat%2C%0D%0A%0D%0ACould%20you%20please%20send%20me%20your%20CV%20in%20English%3F%0D%0A%0D%0AThank%20you%21) · [Запросить резюме на русском](mailto:bekbolat.umenov@gmail.com?subject=%D0%97%D0%B0%D0%BF%D1%80%D0%BE%D1%81%20%D1%80%D0%B5%D0%B7%D1%8E%D0%BC%D0%B5%20%D0%BD%D0%B0%20%D1%80%D1%83%D1%81%D1%81%D0%BA%D0%BE%D0%BC%20%D1%8F%D0%B7%D1%8B%D0%BA%D0%B5&body=%D0%91%D0%B5%D0%BA%D0%B1%D0%BE%D0%BB%D0%B0%D1%82%2C%20%D0%B7%D0%B4%D1%80%D0%B0%D0%B2%D1%81%D1%82%D0%B2%D1%83%D0%B9%D1%82%D0%B5%21%0D%0A%0D%0A%D0%9F%D1%80%D0%B8%D1%88%D0%BB%D0%B8%D1%82%D0%B5%2C%20%D0%BF%D0%BE%D0%B6%D0%B0%D0%BB%D1%83%D0%B9%D1%81%D1%82%D0%B0%2C%20%D0%B2%D0%B0%D1%88%D0%B5%20%D1%80%D0%B5%D0%B7%D1%8E%D0%BC%D0%B5%20%D0%BD%D0%B0%20%D1%80%D1%83%D1%81%D1%81%D0%BA%D0%BE%D0%BC%20%D1%8F%D0%B7%D1%8B%D0%BA%D0%B5.%0D%0A%0D%0A%D0%A1%D0%BF%D0%B0%D1%81%D0%B8%D0%B1%D0%BE%21) · [LinkedIn](https://www.linkedin.com/in/bekbolat-umenov)

I’m one of two analysts at **Naimi.kz**, a services marketplace in Kazakhstan. I build tools that let teams explore data with AI. I also design experiments to guide pricing and subscription decisions.

<details>
<summary><strong>Обо мне на русском</strong></summary>

**Аналитик данных | ИИ-решения и продукты на основе данных**

Я Бекболат Уменов, один из двух аналитиков в Naimi.kz. Предложил создать Naimi Wiki, спроектировал архитектуру и реализовал платформу с помощью ИИ. С учётом предложений коллег определяю, какие функции развивать дальше. Через MCP подключил ИИ-ассистентов к базе знаний и хранилищу данных. Теперь продуктовая команда самостоятельно отвечает на большинство типовых вопросов.

Внедрил dbt и сократил время ночной сборки моделей с 79 до 43 минут. Проектирую и анализирую A/B-тесты. В эксперименте с 35 887 специалистами мы проверили, что изменится, если пользователи будут сами включать автопродление. Конверсия в покупку за 30 дней выросла на 1,42 п. п., а выручка от тарифов на пользователя за 90 дней снизилась на 6,6%. Команда сохранила автопродление по умолчанию.

В открытых проектах показываю на синтетических данных, как [описать метрики для ИИ-ассистента](https://github.com/bekbolatumenov/mcp-semantic-analytics/blob/main/contracts/metrics.yaml) и [оценить результаты эксперимента](https://github.com/bekbolatumenov/marketplace-monetization-dbt/blob/main/reports/experiment_summary.md).

</details>

## Selected work as a Product Analyst

- **Naimi Wiki.** I designed the platform, set its roadmap and built it with AI coding tools. It connects AI assistants to our warehouse and **1,300+ wiki pages** via MCP. The product team now answers most routine questions on its own.
- **Data warehouse.** I built a PostgreSQL warehouse with dbt, 580+ tables and 2,740+ automated tests. I cut nightly model build time from **79 to 43 minutes** by optimizing SQL and running models in parallel.
- **Subscriptions.** In an A/B test I analyzed across 35,887 providers, making auto-renewal opt-in raised 30-day purchase conversion by **1.42 percentage points** but lowered 90-day subscription revenue per user by **6.6%**. We kept auto-renewal on by default.

## Explore the code

Both projects run locally on synthetic data.

### [MCP Semantic Analytics](https://github.com/bekbolatumenov/mcp-semantic-analytics)

If only 10 of 100 participants pay, average revenue per user still uses all 100. The [metric catalog](https://github.com/bekbolatumenov/mcp-semantic-analytics/blob/main/contracts/metrics.yaml) shows how an AI assistant can look up the denominator, source table and SQL before answering.

### [Marketplace Monetization](https://github.com/bekbolatumenov/marketplace-monetization-dbt)

When can higher conversion mean less revenue? See how the [dbt model](https://github.com/bekbolatumenov/marketplace-monetization-dbt/blob/main/dbt_project/models/marts/fct_experiment_autorenewal.sql) tracks purchases and renewals, review the [data quality checks](https://github.com/bekbolatumenov/marketplace-monetization-dbt/blob/main/scripts/verify_parity.py) and read the decision in the [experiment report](https://github.com/bekbolatumenov/marketplace-monetization-dbt/blob/main/reports/experiment_summary.md).

**Tools** · SQL · PostgreSQL · dbt · Python · DuckDB · MCP · Amplitude · Power BI

**Contact** · [bekbolat.umenov@gmail.com](mailto:bekbolat.umenov@gmail.com)
