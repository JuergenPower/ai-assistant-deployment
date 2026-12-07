# LangChain

Das LangChain Ökosystem besteht aus 3 wesentlichen Produkten.

1. LangChain: Bibliothek mit Abstraktionen und Komponenten für LLM-Anwendungen: Modelle, Prompts, Tools, Dokumente und deren Zusammenspiel.
2. LangGraph: Framework zur Steuerung komplexer, zustandsbehafteter Workflows und Agenten.
3. LangSmith: Plattform für Tracing, Debugging, Evaluation und Monitoring von LLM-Anwendungen und Agenten.

## LangChain

LangChain bietet eine Bibliothek auf wiederverwertbaren Abstraktionen und Schnittstellen für:

- Modellanbindung
- Nachrichten- und Prompt-Verwaltung
- Tool-Definitionen und Tool-Aufrufe
- Strukturierte Ein- und Ausgaben
- Kombination mehrerer Verarbeitungsschritte

### Runnables und LCEL

Das Runnable ist ein zentrales LangChain Konzept:

Input -> Runnable -> Output

Konketes Beispiel:

User Frage -> Prompt Template -> LLM -> Output Parser -> Antwort

### LCEL – LangChain Expression Language

#### Serielle Auführung

chain = prompt | llm | output_parser
result = chain.invoke({"topic": "LangGraph"})

Eine "chain" aus Runnables ist selbst wieder ein Runnable und unterstützt damit ebenfalls u.A.:

- invoke() 	– einzelne Ausführung
- batch() 	– mehrere Eingaben verarbeiten
- stream() 	– Ergebnisse schrittweise liefern
- ainvoke() – asynchrone Ausführung

Das heißt auch Chains können wiederum durch Pipes ( | ) kombiniert werden. Dieses Prinzip heißt "Komposition".

#### Parallele Auführung

parallel = RunnableParallel(
    category=category_chain,
    summary=summary_chain
)

#### Verzweigungen

branch = RunnableBranch(
    (is_technical, technical_chain),
    (is_travel, travel_chain),
    default_chain
)

Fazit: LCEL eignet sich zur Definitionvon Workflows aber üblicherweise KEINE agentischen Workflows. Es gibt kein LLM das nach einen Step über das weitere Vorgehen entscheidet, bzw die entscheidet wann eine agentic Loop verlassen wird.

### Agents

Ein Agent besteht aus:

- Model: trifft Entscheidungen.
- Tools: verfügbare Funktionen, die er aufrufen kann.
- Agent Loop: wiederholt Entscheidungen und Tool-Aufrufe, bis eine Antwort vorliegt.

## LangGraph

LangGraph modelliert die Ausführung als Graph.

Die wichtigsten Konzepte:

Konzept					Bedeutung
State					Daten, die während des Workflows verfügbar sind
Node					Ein Verarbeitungsschritt, z. B. LLM-Aufruf oder Tool-Ausführung
Edge					Übergang zwischen Nodes
Conditional Edge		Abhängigkeitsbasierte Entscheidung über den nächsten Schritt
Checkpoint				Gespeicherter Zustand zur späteren Fortsetzung
Interrupt				Workflow unterbrechen, z. B. für menschliche Freigabe

Ein Workflow, Graph, "agentic loop" wird definiert indem man definiert wie der State aussieht
und anschlißend Nodes hinzufügt. Üblicherweise besteht ein State hauptsächlich aus einer Liste aus "messages" die 
bei jedem "node" erweitert wird. Einen node kann man sich als Funktione vorstellen die einen State bekommt und einen neuen erweiterten 
oder angepassten State zurückliefert. Typische nodes sind das LL-Modell und sämtliche tools. Außerdem gibt es einen START und einen END node.
Die nodes werden durch edges verbunden, die die Übergänge zwischen den nodes definieren.

Beispiel eines kleinen agentic loop workflows:

    graph_builder = StateGraph(AgentState)
    graph_builder.add_node("assistant", call_model)
    graph_builder.add_node("tools", tool_node)
    graph_builder.add_node("reserve_tavily_credits", reserve_tavily_credits)
    graph_builder.add_node("report_tavily_tool_limit", report_tavily_tool_limit)
    graph_builder.add_edge(START, "assistant")
    graph_builder.add_conditional_edges(
        "assistant",
        route_after_assistant,
        {
            "reserve_tavily_credits": "reserve_tavily_credits",
            "report_tavily_tool_limit": "report_tavily_tool_limit",
            "finish": END,
        },
    )
    graph_builder.add_edge("reserve_tavily_credits", "tools")
    graph_builder.add_edge("tools", "assistant")
    graph_builder.add_edge("report_tavily_tool_limit", "assistant")
    return graph_builder.compile()