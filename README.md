# TP4 : Introduction à LangGraph — Workflows Conditionnels et Outils Multi-Agents

Ce projet présente l'apprentissage et la mise en œuvre de **LangGraph**, une extension de l'écosystème LangChain conçue pour créer des applications multi-agents cycliques et basées sur des graphes d'états ordonnés.

Le projet explore la gestion d'états partagés, les nœuds d'exécution, le routage conditionnel et la déclaration d'outils mathématiques réutilisables.

---

#  Fonctionnalités Implémentées

- **Graphes d'États Ordonnés (`StateGraph`)** : Création d'une structure logicielle où chaque étape est un nœud manipulant et enrichissant un état centralisé.
- **Routage Conditionnel (`Conditional Edges`)** : Implémentation d'un routeur logique aiguillant le flux de données en temps réel selon les propriétés de l'état.
- **Déclaration d'Outils (`@tool`)** : Conception d'outils réutilisables typés (`add`, `multiply`, `divide`) avec des docstrings explicites pour de futures intégrations avec des agents LLM autonomes.

---

# 🛠️ Analyse Globale du Code

Le notebook `tp4.ipynb` est structuré autour de deux grandes parties :

1. Construction d’un graphe de décision RH complet.
2. Définition d’outils spécialisés réutilisables.

---

## 1. Structure de l'État : `EmployeeState`

Le graphe repose sur un dictionnaire typé (`TypedDict`) représentant la mémoire partagée entre tous les nœuds.

```python
from typing import TypedDict, Literal

class EmployeeState(TypedDict):
    name: str
    salary: float
    age: int
    decision: Literal["std_hr", "forced_hr"]
    result: str
```

---

## 2. Définition des Nœuds Logiques

Trois nœuds principaux sont utilisés pour modifier l’état partagé :

- `analyze_employee` : Analyse l’âge et le salaire pour définir le type de traitement.
- `standard_hr_process` : Traite le dossier selon le protocole RH standard.
- `forced_hr_process` : Applique un traitement RH forcé ou exceptionnel.

### Exemple : fonction d’analyse

```python
def analyze_employee(state: EmployeeState) -> EmployeeState:
    age = state['age']
    salary = state['salary']

    if age <= 30 and salary <= 40000:
        state['decision'] = "std_hr"
    else:
        state['decision'] = "forced_hr"

    print(f"Le dossier de {state['name']} a été analysé")

    return state
```

---

## 3. Fonction de Routage

La fonction `router` sert de mécanisme d’aiguillage dans le graphe.  
Elle lit simplement la valeur du champ `decision`.

```python
def router(state: EmployeeState):
    return state['decision']
```

---

## 4. Assemblage et Compilation du Graphe

Les nœuds et transitions sont connectés de `START` à `END`.

```python
from langgraph.graph import StateGraph, START, END

workflow = StateGraph(EmployeeState)

# Ajout des nœuds
workflow.add_node("analyze_node", analyze_employee)
workflow.add_node("standard_hr_node", standard_hr_process)
workflow.add_node("forced_hr_node", forced_hr_process)

# Définition des connexions
workflow.add_edge(START, "analyze_node")

workflow.add_conditional_edges(
    "analyze_node",
    router,
    {
        "std_hr": "standard_hr_node",
        "forced_hr": "forced_hr_node"
    }
)

workflow.add_edge("standard_hr_node", END)
workflow.add_edge("forced_hr_node", END)

# Compilation du graphe
graph = workflow.compile()
```

---

#  Visualisation du Workflow

Le graphe logique obtenu est le suivant :

```text
       +---------+
       |  START  |
       +----+----+
            |
            v
  +------------------+
  |   analyze_node   |
  +--------+---------+
           |
           | (Conditional Router)
           +-----------------------+
           |                       |
           v                       v
+--------------------+   +-------------------+
|  standard_hr_node  |   |  forced_hr_node   |
+----------+---------+   +---------+---------+
           |                       |
           +-----------+-----------+
                       |
                       v
                    +-----+
                    | END |
                    +-----+
```

---

#  Scénarios de Test Exécutés

Le graphe a été testé avec succès sur deux profils distincts.

## Scénario Standard

- **Employé** : Mohamed
- **Âge** : 24 ans
- **Salaire** : 20 000 MAD

### Parcours

```text
START → analyze_node → standard_hr_node → END
```

### Résultat

```text
Le dossier de mohamed a été traité de manière standard
```

---

## Scénario Forcé

- **Employée** : Hanane
- **Âge** : 35 ans
- **Salaire** : 30 000 MAD

### Parcours

```text
START → analyze_node → forced_hr_node → END
```

### Résultat

```text
Le dossier de hanane a été traité de manière forcée
```

---

#  Création d'Outils pour Agents Autonomes

Dans la dernière partie du notebook, plusieurs outils sont créés via le décorateur `@tool` de LangChain.

Ces outils permettent à un agent LLM de déléguer des calculs mathématiques afin d’éviter les hallucinations numériques.

```python
from langchain.tools import tool

@tool
def add(a: float, b: float):
    """Add 2 numbers a and b"""
    return a + b

@tool
def multiply(a: float, b: float):
    """Multiply 2 numbers a and b"""
    return a * b

@tool
def divide(a: float, b: float):
    """Divide a by b"""
    return a / b

tools = [add, multiply, divide]
```