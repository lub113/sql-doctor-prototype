# sql-doctor-prototype
SQL Doctor" позволяет пользователю вводить Запросы в консоли и мгновенно получать цветной и структурированн отчёт, включающий анализ производительности, оценку риска и конкретные рекомендации по оптимизации.
Import json
from colorama import init, Fore, Style

# Инициализация colorama (чтобы работало в Windows и Linux)
init(autoreset=True)

def get_dummy_explain_plan(query):
    if "big_sales_table" in query:
        return {
            "Node Type": "Seq Scan",
            "Relation Name": "big_sales_table",
            "Total Cost": 50000.00,
            "Rows": 1_000_000,
            "Plan Width": 64
        }
    elif "small_table_with_index" in query:
        return {
            "Node Type": "Index Scan",
            "Index Name": "idx_small_table_id",
            "Relation Name": "small_table",
            "Total Cost": 30.5,
            "Rows": 10,
            "Plan Width": 32
        }
    elif "moderate_query" in query:
        return {
            "Node Type": "Hash Join",
            "Relation Name": "orders",
            "Total Cost": 200.0,
            "Rows": 25000,
            "Plan Width": 128
        }
    elif "complex_query" in query:
        return {
            "Node Type": "Nested Loop",
            "Relation Name": "employees",
            "Total Cost": 1500.0,
            "Rows": 200000,
            "Plan Width": 96
        }
    elif "bitmap_scan" in query:
        return {
            "Node Type": "Bitmap Heap Scan",
            "Relation Name": "large_indexed_table",
            "Total Cost": 150.0,
            "Rows": 5000,
            "Plan Width": 48
        }
    else:
        return {
            "Node Type": "Seq Scan",
            "Relation Name": "unknown_table",
            "Total Cost": 20000.0,
            "Rows": 300000,
            "Plan Width": 80
        }

def analyze_plan(plan):
    recommendations = []
    risk_score = 0
    node_type = plan.get("Node Type")
    total_cost = plan.get("Total Cost", 0)
    rows = plan.get("Rows", 0)
    plan_width = plan.get("Plan Width", 0)
    relation_name = plan.get("Relation Name", "")

    if node_type in ["Seq Scan", "Sequential Scan"]:
        if total_cost > 1000 and rows > 1000:
            recommendations.append({
                "problem": f"Полное сканирование таблицы {relation_name} (Seq Scan).",
                "solution": "Создайте индекс на столбце, используемом в WHERE."
            })
            risk_score += 50
    elif node_type in ["Index Scan", "Index Only Scan", "Bitmap Index Scan"]:
        if total_cost > 50:
            recommendations.append({
                "problem": f"Высокая стоимость {node_type.lower()} для {relation_name}.",
                "solution": "Проверьте условия фильтрации для возможной оптимизации."
            })
            risk_score += 20

    if total_cost > 10000:
        recommendations.append({
            "problem": "Очень высокая общая стоимость запроса.",
            "solution": "Оптимизируйте запрос и индексирование, проверьте план выполнения."
        })
        risk_score += 30

    if rows > 100000:
        recommendations.append({
            "problem": "Обработка большого объема строк.",
            "solution": "Используйте более селективные условия или префиксные индексы."
        })
        risk_score += 15

    if plan_width > 100:
        recommendations.append({
            "problem": "Широкий план выполнения.",
            "solution": "Оптимизируйте запрос для снижения ширины исходных данных."
        })
        risk_score += 10

    if node_type in ["Hash Join", "Merge Join"] and total_cost > 500:
        recommendations.append({
            "problem": f"{node_type} может быть неэффективным при большом объеме данных.",
            "solution": "Рассмотрите возможность использования других типов соединений или оптимизации данных."
        })
        risk_score += 10

    return {
        "risk_score": min(risk_score, 100),
        "recommendations": recommendations,
        "raw_plan": plan
    }

def sql_doctor(query):
    print(f"\n🔎 Анализируем запрос:\n{Fore.CYAN}{query}{Style.RESET_ALL}\n")
    plan = get_dummy_explain_plan(query)
    analysis_result = analyze_plan(plan)

    risk_score = analysis_result['risk_score']
    print("--- Отчёт SQL Doctor ---")
    print(f"Оценка риска: {Fore.MAGENTA}{risk_score} / 100{Style.RESET_ALL}")

    if risk_score >= 80:
        print(f"Вердикт: {Fore.RED}🟥 Критичный риск производительности.{Style.RESET_ALL}")
    elif risk_score >= 40:
        print(f"Вердикт: {Fore.YELLOW}🟨 Высокий риск. Требуется внимание.{Style.RESET_ALL}")
    else:
        print(f"Вердикт: {Fore.GREEN}🟩 Низкий риск. Запрос оптимизирован.{Style.RESET_ALL}")

    print("\nПроблемы и рекомендации:")
    if not analysis_result['recommendations']:
        print(f"  {Fore.GREEN}✅ Проблем не найдено. Отличная работа!{Style.RESET_ALL}")
    else:
        for rec in analysis_result['recommendations']:
            print(f"  - {Fore.RED}Проблема:{Style.RESET_ALL} {rec['problem']}")
            print(f"    {Fore.GREEN}Решение:{Style.RESET_ALL} {rec['solution']}")

    print("\nВизуализация плана выполнения:")
    print(Fore.CYAN + json.dumps(analysis_result['raw_plan'], indent=2) + Style.RESET_ALL)
    print("="*50)

def main():
    print(Fore.BLUE + "🚀 SQL Doctor CLI запущен!" + Style.RESET_ALL)
    print("Введите SQL-запрос (или 'exit' для выхода)\n")
    while True:
        query = input(Fore.YELLOW + "sql> " + Style.RESET_ALL)
        if query.lower() in ["exit", "quit", "q"]:
            print(Fore.MAGENTA + "👋 Завершение работы SQL Doctor." + Style.RESET_ALL)
            break
        sql_doctor(query)

if __name__ == "__main__":
    main()
    
