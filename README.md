## Documentação Site do IFNMG – Campus Januária


### Visualização Geral
Este documento especifica os requisitos funcionais, o comportamento esperado e os fluxos de navegação do portal institucional do **Instituto Federal do Norte de Minas Gerais (IFNMG) – Campus Januária**. O objetivo do portal é centralizar informações acadêmicas, notícias, projetos de extensão e facilitar o acesso aos serviços da instituição para alunos, servidores e a comunidade externa.

### Página Inicial

-   O banner será dinâmico com os principais tópicos.

-   Terá o destaque das últimas notícias.

-   O menu lateral esquerdo permitirá navegar.

```mermaid
flowchart TD
    Home[Página Inicial - Campus Januária]
    
    Home --> Banner[Banner Dinâmico]
    Home --> Noticias[Últimas Notícias]
    Home --> Menu[Menu Lateral Esquerdo]
    Home --> Busca[Barra de Pesquisa Global]
    Home --> Lower[Seção de Transparência Rápida]

    Menu --> Ensino[Ensino / Cursos]
    Menu --> Extensao[Extensão]
    Menu --> Solicitacao[Solicitação e Requerimentos]
    
    Ensino --> Sup[Cursos Superiores]
    Sup --> Boxes[Listagem em Boxes]
    Boxes -->|Clique no Curso| Detalhes[Página do Curso]
    
    Detalhes --> CH[Carga Horária]
    Detalhes --> Doc[Corpo Docente]
    Detalhes --> PPC[Projeto Pedagógico - PPC]

    Extensao --> Proj[Projetos e Programas]
    Extensao --> EditaisExt[Editais e Estágios]

    Solicitacao --> Orientacao[Orientação Sobre o Cajuí]
    Solicitacao --> Links[Links de Formulários Relevantes]
    Solicitacao --> Email[Emails de Contato]

    Lower --> Externo1[Documentos Externos]
    Lower --> Externo2[Sites governamentais de interesse]
```

### Motor de Pesquisa

-   A pesquisa busca termo em toda a Instituição, não se reservando ao campus Januária.
    
-   Ele por padrão ordena pelos mais recentes e oferta outras opções de ordenamento.
    
-   Ele apresenta os resultados grifando o termo do artigo em resumo.
    
-   Pesquisa termos em setores do site com notícias.


```mermaid
flowchart LR
    subgraph Entrada [1. Interface do Usuário]
        A([Digita termo na busca]) --> B[Envia pesquisa]
    end

    subgraph Processamento [2. Motor de Busca Global]
        B --> C[(Varre toda a Rede IFNMG)]
        C --> D[Filtra Notícias e Setores]
        D --> E{Encontrou resultados?}
        E -- Não --> F[Exibe aviso de nenhum resultado]
        E -- Sim --> G[Ordena pelos mais recentes]
        G --> H[Grifa termo]
        L --> H
    end

    subgraph Saida [3. Exibição]
        H --> I[Lista resultados na tela]
        I --> J{Alterar ordem?}
        J -- Sim --> L[Ordena pela ordem escolhida]
        J -- Não --> K([Fim])
    end
```
### Ensino/ Curso/ Cursos Superiores

-   Acesso a listagem dos cursos ofertados.
    
-   Ao clicar nos boxes dos respectivos cursos terá mais informações.

-   Informações como carga horária, corpo docente e projeto pedagógico do curso.

```mermaid
stateDiagram-v2
    [*] --> PaginaInicial
    PaginaInicial --> MenuLateral
    MenuLateral --> ListaCursosSuperiores
    
    state ListaCursosSuperiores {
        [*] --> ExibindoBoxes
        ExibindoBoxes --> CursoSelecionado
    }
    
    CursoSelecionado --> DetalhesDoCurso : Carrega página
    
    state DetalhesDoCurso {
        VisualizandoInfo : Carga Horária & Corpo Docente
        VisualizandoInfo --> DownloadPPC : Clica no Projeto Pedagógico
    }
    
    DetalhesDoCurso --> [*]
```

### Extensão
- Acesso as informações sobre a relação e integração do campus com a sociedade.
- Informações presentes:
    - Diretoria de Extensão.
    - Departamento de Relações Empresariais e Comunitárias.
    - Coordenadoria de Estágios e Empregos.
    - Coordenadoria de Projetos de Extensão e Cultura.
    - Editais.
    - PIBED.
    - Regulamentos e Legislação.
    - Visitas Técnicas.
