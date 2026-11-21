<html>
<body>
<!--StartFragment--><h1 dir="ltr">Minha Refeição — Implementação do cenário "Assinar Plano de Refeições"</h1>

<p dir="ltr">Entrega 4 — Implementação do Cenário do Caso de Uso (Java).</p>

<h2 dir="ltr">Conteúdo da Wiki</h2>

<div dir="ltr">
Página | O que tem
-- | --
Diagramas | Diagrama de sequência (com a fronteira) e diagrama de classes de projeto como foram implementados
Correspondência UML ↔ Código | Para cada mensagem do diagrama de sequência, a classe e o método Java; ajustes feitos na implementação
Roteiro do Vídeo | Roteiro da explicação do código com os diagramas e das demonstrações
Persistência | Arquivos CSV usados e seus formatos

</div>

<h2 dir="ltr">Links da entrega</h2>

<ul dir="ltr">
<li><strong>Código-fonte e README (como executar):</strong> https://github.com/biasdbianco-web/parte-4-proj-de-software-</li>
<li><strong>Vídeo de explicação:</strong> https://drive.google.com/file/d/1nRyOy5-hWgnRBJrtLJeWVOplh53IqKn5/view?usp=drive_link </li>
</ul>

<h2 dir="ltr" style="">Resumo</h2>

<p dir="ltr" style="">O cenário foi implementado em <strong>Java 17</strong> com três camadas: <strong>fronteira</strong> (<code dir="ltr">TelaAssinatura</code>, console), <strong>controle</strong> (<code dir="ltr">AssinaturaController</code>) e <strong>entidades de domínio</strong> (<code dir="ltr">Assinatura</code>, <code dir="ltr">Pedido</code>, <code dir="ltr">Pagamento</code>…), mais catálogos que persistem em <strong>arquivos CSV</strong> e serviços simulados (SMS, operadora de cartão, gerador de protocolo).
Foram implementados o <strong>fluxo principal</strong> e os fluxos alternativos <strong>FA1</strong> (código inválido), <strong>FA2</strong> (quantidade acima do plano) e <strong>FA3</strong> (pagamento não autorizado).</p>

<p dir="ltr" style="">Autoria: <strong>Beatriz Savazzi Del Bianco</strong>.</p><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Diagramas (versão implementada)</h1>
<p>Os diagramas da fase de projeto foram mantidos. A implementação apenas acrescentou a <strong>fronteira</strong> (<code>TelaAssinatura</code>), que no diagrama anterior estava implícita na comunicação do Assinante com o controlador, e a classe de persistência <code>RepositorioAssinaturas</code>. Os ajustes estão listados na página <a href="https://claude.ai/chat/Correspondencia-UML-Codigo">Correspondência UML ↔ Código</a>.</p>
<h2>1. Diagrama de sequência — Fluxo principal (com a fronteira)</h2>
<pre><code class="language-mermaid">sequenceDiagram
    actor A as Assinante
    participant T as :TelaAssinatura
    participant C as :AssinaturaController
    participant CA as :CatalogoAssinantes
    participant SMS as :ServicoSMS
    participant CP as :CatalogoPlanos
    participant AS as :Assinatura
    participant AN as :Assinante
    participant CD as :Cardapio
    participant P as :Pedido
    participant PG as :Pagamento
    participant OP as :OperadoraCartaoCredito
    participant GP as :GeradorProtocolo
    participant R as :RepositorioAssinaturas

    Note over A,R: Tela 1 e 2 - identificação (passos 1 a 4)
    A-&gt;&gt;T: digita o celular
    T-&gt;&gt;C: informarCelular(celular)
    C-&gt;&gt;CA: buscarOuCriar(celular)
    C-&gt;&gt;SMS: enviarCodigo(celular)
    A-&gt;&gt;T: digita o código
    T-&gt;&gt;C: informarCodigo(codigo)
    C-&gt;&gt;SMS: validarCodigo(celular, codigo)
    SMS--&gt;&gt;C: valido
    C--&gt;&gt;T: VALIDO

    Note over A,R: Tela 3 e 4 - plano e preferências (passos 5 a 9)
    T-&gt;&gt;C: listarPlanos()
    C-&gt;&gt;CP: listarDisponiveis()
    A-&gt;&gt;T: escolhe o plano
    T-&gt;&gt;C: selecionarPlano(idPlano)
    C-&gt;&gt;CP: buscarPorId(idPlano)
    C-&gt;&gt;AS: new Assinatura(assinante, plano)
    AS-&gt;&gt;P: new Pedido()
    A-&gt;&gt;T: informa preferências
    T-&gt;&gt;C: informarPreferencias(preferencias)
    C-&gt;&gt;AN: definirPreferencias(preferencias)
    C-&gt;&gt;CA: salvar()

    Note over A,R: Tela 5 a 7 - montagem do pedido (passos 10 a 19)
    T-&gt;&gt;C: listarPratos(PRINCIPAL)
    C-&gt;&gt;CD: listarPratos(categoria, preferencias)
    A-&gt;&gt;T: escolhe os pratos
    T-&gt;&gt;C: selecionarPratos(ids)
    C-&gt;&gt;AS: adicionarRefeicoes(pratos)
    AS-&gt;&gt;P: adicionarItem(prato, quantidade)
    T-&gt;&gt;C: selecionarAcompanhamentos(ids) / selecionarSobremesas(ids)
    C-&gt;&gt;AS: adicionarRefeicoes(pratos)
    T-&gt;&gt;C: consultarResumoPedido()
    C-&gt;&gt;P: getComposicao()

    Note over A,R: Tela 8 a 11 - entrega, pagamento e confirmação (passos 20 a 32)
    A-&gt;&gt;T: informa o endereço
    T-&gt;&gt;C: informarEndereco(endereco)
    C-&gt;&gt;AS: definirEndereco(endereco)
    C-&gt;&gt;AS: alterarStatus(AGUARDANDO_PAGAMENTO)
    C-&gt;&gt;AS: calcularValorTotal()
    A-&gt;&gt;T: informa o cartão
    T-&gt;&gt;C: informarDadosPagamento(cartao)
    C-&gt;&gt;PG: new Pagamento(valor, cartao)
    C-&gt;&gt;OP: autorizar(cartao, valor)
    OP--&gt;&gt;C: true
    C-&gt;&gt;PG: registrar()
    C-&gt;&gt;AS: ativar(pagamento)
    C-&gt;&gt;GP: gerar()
    C-&gt;&gt;AS: definirProtocolo(numero)
    C-&gt;&gt;R: salvar(assinatura)
    T-&gt;&gt;C: obterResumoConfirmacao()
    C-&gt;&gt;AS: getResumoConfirmacao()
    C--&gt;&gt;T: ResumoAssinatura
    T--&gt;&gt;A: Tela 11 - assinatura ativa
</code></pre>
<p>Os fluxos alternativos (FA1, FA2 e FA3) estão nos diagramas de sequência da atividade anterior. Na implementação, cada um corresponde a:</p>

Fluxo | Onde está no código
-- | --
FA1 – código inválido | AssinaturaController.informarCodigo devolve INVALIDO ou TENTATIVAS_ESGOTADAS (invalida o código no ServicoSMS); TelaAssinatura.telaConfirmarCodigo reenvia o SMS
FA2 – quantidade excedida | Assinatura.adicionarRefeicoes lança QuantidadeExcedidaException; TelaAssinatura.telaPratosPrincipais informa o limite e pede novo ajuste
FA3 – pagamento não autorizado | informarDadosPagamento devolve false; TelaAssinatura.telaPagamento oferece tentar de novo ou cancelarAssinatura() (status ENCERRADA)


<h2>2. Diagrama de classes de projeto (implementado)</h2>
<pre><code class="language-mermaid">classDiagram
    direction TB

    class TelaAssinatura {
        &lt;&lt;fronteira&gt;&gt;
        +iniciar() void
    }

    class AssinaturaController {
        &lt;&lt;controlador&gt;&gt;
        -assinaturaAtual : Assinatura
        +informarCelular(celular) void
        +informarCodigo(codigo) ResultadoCodigo
        +listarPlanos() List~PlanoAssinatura~
        +selecionarPlano(idPlano) PlanoAssinatura
        +informarPreferencias(preferencias) void
        +listarPratos(categoria) List~Prato~
        +selecionarPratos(ids) void
        +selecionarAcompanhamentos(ids) void
        +selecionarSobremesas(ids) void
        +consultarResumoPedido() List~ItemPedido~
        +informarEndereco(endereco) double
        +informarDadosPagamento(cartao) boolean
        +obterResumoConfirmacao() ResumoAssinatura
        +cancelarAssinatura() void
    }

    class CatalogoAssinantes {
        &lt;&lt;collection&gt;&gt;
        +buscarOuCriar(celular) Assinante
        +salvar() void
    }
    class CatalogoPlanos {
        &lt;&lt;collection&gt;&gt;
        +listarDisponiveis() List~PlanoAssinatura~
        +buscarPorId(idPlano) PlanoAssinatura
    }
    class Cardapio {
        &lt;&lt;collection&gt;&gt;
        +listarPratos(categoria, preferencias) List~Prato~
    }
    class RepositorioAssinaturas {
        &lt;&lt;persistencia&gt;&gt;
        +salvar(assinatura) void
        +listarResumos() List~String~
    }
    class ServicoSMS {
        &lt;&lt;servico&gt;&gt;
        +enviarCodigo(celular) void
        +validarCodigo(celular, codigo) boolean
        +invalidarCodigo(celular) void
    }
    class GeradorProtocolo {
        &lt;&lt;servico&gt;&gt;
        +gerar() String
    }
    class OperadoraCartaoCredito {
        &lt;&lt;ator externo&gt;&gt;
        +autorizar(cartao, valor) boolean
    }

    class Assinante {
        -celular : String
        -nome : String
        +definirPreferencias(tipos) void
    }
    class PreferenciaAlimentar {
        -tipo : String
    }
    class PlanoAssinatura {
        -tipo : String
        -quantidadeRefeicoes : int
        -periodicidade : String
        -valor : double
    }
    class Assinatura {
        -status : StatusAssinatura
        -numeroProtocolo : String
        -dataContratacao : Date
        -previsaoPrimeiraEntrega : Date
        +adicionarRefeicoes(pratos) void
        +definirEndereco(endereco) void
        +alterarStatus(status) void
        +calcularValorTotal() double
        +ativar(pagamento) void
        +definirProtocolo(numero) void
        +encerrarSemAtivacao() void
        +getResumoConfirmacao() ResumoAssinatura
    }
    class Pedido {
        -status : String
        -dataCriacao : Date
        +adicionarItem(prato, quantidade) void
        +getComposicao() List~ItemPedido~
        +getQuantidadeTotal() int
        +getQuantidadePorCategoria(categoria) int
        +aprovar() void
    }
    class ItemPedido {
        -quantidade : int
    }
    class Prato {
        -nome : String
        -categoria : CategoriaPrato
        -descricao : String
    }
    class EnderecoEntrega {
        -rua : String
        -numero : String
        -cidade : String
        -cep : String
        -complemento : String
    }
    class Pagamento {
        -valor : double
        -status : String
        -dataPagamento : Date
        +registrar() void
    }
    class CartaoCredito {
        -numero : String
        -validade : String
        -nomeImpresso : String
    }
    class StatusAssinatura {
        &lt;&lt;enumeration&gt;&gt;
        EM_CRIACAO
        AGUARDANDO_PAGAMENTO
        ATIVA
        ENCERRADA
    }
    class CategoriaPrato {
        &lt;&lt;enumeration&gt;&gt;
        PRINCIPAL
        ACOMPANHAMENTO
        SOBREMESA
    }
    class QuantidadeExcedidaException {
        &lt;&lt;exception&gt;&gt;
        -limite : int
    }

    TelaAssinatura --&gt; AssinaturaController : envia estímulos
    AssinaturaController --&gt; CatalogoAssinantes : usa
    AssinaturaController --&gt; CatalogoPlanos : usa
    AssinaturaController --&gt; Cardapio : usa
    AssinaturaController --&gt; ServicoSMS : usa
    AssinaturaController --&gt; GeradorProtocolo : usa
    AssinaturaController --&gt; OperadoraCartaoCredito : solicita autorização
    AssinaturaController --&gt; RepositorioAssinaturas : persiste
    AssinaturaController --&gt; Assinatura : coordena

    CatalogoAssinantes o-- Assinante : guarda
    CatalogoPlanos o-- PlanoAssinatura : guarda
    Cardapio o-- Prato : disponibiliza

    Assinante "1" *-- "0..*" PreferenciaAlimentar : possui
    Assinante "1" --&gt; "0..*" Assinatura : contrata
    Assinatura "0..*" --&gt; "1" PlanoAssinatura : refere-se a
    Assinatura "1" *-- "1" Pedido : gera
    Assinatura "1" o-- "1" EnderecoEntrega : entrega em
    Assinatura "1" *-- "0..1" Pagamento : gera
    Assinatura --&gt; StatusAssinatura
    Pedido "1" *-- "1..*" ItemPedido : contém
    ItemPedido "0..*" --&gt; "1" Prato : refere-se a
    Prato --&gt; CategoriaPrato
    Pagamento "0..*" --&gt; "1" CartaoCredito : realizado com
    Pagamento "0..*" --&gt; "1" OperadoraCartaoCredito : autorizado por
    Assinatura ..&gt; QuantidadeExcedidaException : lança
</code></pre></body></html><!--EndFragment-->
</body>
</html># Diagramas (versão implementada)

Os diagramas da fase de projeto foram mantidos. A implementação apenas acrescentou a **fronteira** (`TelaAssinatura`), que no diagrama anterior estava implícita na comunicação do Assinante com o controlador, e a classe de persistência `RepositorioAssinaturas`. Os ajustes estão listados na página [[Correspondência UML ↔ Código](https://claude.ai/chat/Correspondencia-UML-Codigo)](Correspondencia-UML-Codigo).

## 1. Diagrama de sequência — Fluxo principal (com a fronteira)

```mermaid
sequenceDiagram
    actor A as Assinante
    participant T as :TelaAssinatura
    participant C as :AssinaturaController
    participant CA as :CatalogoAssinantes
    participant SMS as :ServicoSMS
    participant CP as :CatalogoPlanos
    participant AS as :Assinatura
    participant AN as :Assinante
    participant CD as :Cardapio
    participant P as :Pedido
    participant PG as :Pagamento
    participant OP as :OperadoraCartaoCredito
    participant GP as :GeradorProtocolo
    participant R as :RepositorioAssinaturas

    Note over A,R: Tela 1 e 2 - identificação (passos 1 a 4)
    A->>T: digita o celular
    T->>C: informarCelular(celular)
    C->>CA: buscarOuCriar(celular)
    C->>SMS: enviarCodigo(celular)
    A->>T: digita o código
    T->>C: informarCodigo(codigo)
    C->>SMS: validarCodigo(celular, codigo)
    SMS-->>C: valido
    C-->>T: VALIDO

    Note over A,R: Tela 3 e 4 - plano e preferências (passos 5 a 9)
    T->>C: listarPlanos()
    C->>CP: listarDisponiveis()
    A->>T: escolhe o plano
    T->>C: selecionarPlano(idPlano)
    C->>CP: buscarPorId(idPlano)
    C->>AS: new Assinatura(assinante, plano)
    AS->>P: new Pedido()
    A->>T: informa preferências
    T->>C: informarPreferencias(preferencias)
    C->>AN: definirPreferencias(preferencias)
    C->>CA: salvar()

    Note over A,R: Tela 5 a 7 - montagem do pedido (passos 10 a 19)
    T->>C: listarPratos(PRINCIPAL)
    C->>CD: listarPratos(categoria, preferencias)
    A->>T: escolhe os pratos
    T->>C: selecionarPratos(ids)
    C->>AS: adicionarRefeicoes(pratos)
    AS->>P: adicionarItem(prato, quantidade)
    T->>C: selecionarAcompanhamentos(ids) / selecionarSobremesas(ids)
    C->>AS: adicionarRefeicoes(pratos)
    T->>C: consultarResumoPedido()
    C->>P: getComposicao()

    Note over A,R: Tela 8 a 11 - entrega, pagamento e confirmação (passos 20 a 32)
    A->>T: informa o endereço
    T->>C: informarEndereco(endereco)
    C->>AS: definirEndereco(endereco)
    C->>AS: alterarStatus(AGUARDANDO_PAGAMENTO)
    C->>AS: calcularValorTotal()
    A->>T: informa o cartão
    T->>C: informarDadosPagamento(cartao)
    C->>PG: new Pagamento(valor, cartao)
    C->>OP: autorizar(cartao, valor)
    OP-->>C: true
    C->>PG: registrar()
    C->>AS: ativar(pagamento)
    C->>GP: gerar()
    C->>AS: definirProtocolo(numero)
    C->>R: salvar(assinatura)
    T->>C: obterResumoConfirmacao()
    C->>AS: getResumoConfirmacao()
    C-->>T: ResumoAssinatura
    T-->>A: Tela 11 - assinatura ativa
```

Os fluxos alternativos (FA1, FA2 e FA3) estão nos diagramas de sequência da atividade anterior. Na implementação, cada um corresponde a:

| Fluxo | Onde está no código |
|---|---|
| FA1 – código inválido | `AssinaturaController.informarCodigo` devolve `INVALIDO` ou `TENTATIVAS_ESGOTADAS` (invalida o código no `ServicoSMS`); `TelaAssinatura.telaConfirmarCodigo` reenvia o SMS |
| FA2 – quantidade excedida | `Assinatura.adicionarRefeicoes` lança `QuantidadeExcedidaException`; `TelaAssinatura.telaPratosPrincipais` informa o limite e pede novo ajuste |
| FA3 – pagamento não autorizado | `informarDadosPagamento` devolve `false`; `TelaAssinatura.telaPagamento` oferece tentar de novo ou `cancelarAssinatura()` (status `ENCERRADA`) |

## 2. Diagrama de classes de projeto (implementado)

```mermaid
classDiagram
    direction TB

    class TelaAssinatura {
        <<fronteira>>
        +iniciar() void
    }

    class AssinaturaController {
        <<controlador>>
        -assinaturaAtual : Assinatura
        +informarCelular(celular) void
        +informarCodigo(codigo) ResultadoCodigo
        +listarPlanos() List~PlanoAssinatura~
        +selecionarPlano(idPlano) PlanoAssinatura
        +informarPreferencias(preferencias) void
        +listarPratos(categoria) List~Prato~
        +selecionarPratos(ids) void
        +selecionarAcompanhamentos(ids) void
        +selecionarSobremesas(ids) void
        +consultarResumoPedido() List~ItemPedido~
        +informarEndereco(endereco) double
        +informarDadosPagamento(cartao) boolean
        +obterResumoConfirmacao() ResumoAssinatura
        +cancelarAssinatura() void
    }

    class CatalogoAssinantes {
        <<collection>>
        +buscarOuCriar(celular) Assinante
        +salvar() void
    }
    class CatalogoPlanos {
        <<collection>>
        +listarDisponiveis() List~PlanoAssinatura~
        +buscarPorId(idPlano) PlanoAssinatura
    }
    class Cardapio {
        <<collection>>
        +listarPratos(categoria, preferencias) List~Prato~
    }
    class RepositorioAssinaturas {
        <<persistencia>>
        +salvar(assinatura) void
        +listarResumos() List~String~
    }
    class ServicoSMS {
        <<servico>>
        +enviarCodigo(celular) void
        +validarCodigo(celular, codigo) boolean
        +invalidarCodigo(celular) void
    }
    class GeradorProtocolo {
        <<servico>>
        +gerar() String
    }
    class OperadoraCartaoCredito {
        <<ator externo>>
        +autorizar(cartao, valor) boolean
    }

    class Assinante {
        -celular : String
        -nome : String
        +definirPreferencias(tipos) void
    }
    class PreferenciaAlimentar {
        -tipo : String
    }
    class PlanoAssinatura {
        -tipo : String
        -quantidadeRefeicoes : int
        -periodicidade : String
        -valor : double
    }
    class Assinatura {
        -status : StatusAssinatura
        -numeroProtocolo : String
        -dataContratacao : Date
        -previsaoPrimeiraEntrega : Date
        +adicionarRefeicoes(pratos) void
        +definirEndereco(endereco) void
        +alterarStatus(status) void
        +calcularValorTotal() double
        +ativar(pagamento) void
        +definirProtocolo(numero) void
        +encerrarSemAtivacao() void
        +getResumoConfirmacao() ResumoAssinatura
    }
    class Pedido {
        -status : String
        -dataCriacao : Date
        +adicionarItem(prato, quantidade) void
        +getComposicao() List~ItemPedido~
        +getQuantidadeTotal() int
        +getQuantidadePorCategoria(categoria) int
        +aprovar() void
    }
    class ItemPedido {
        -quantidade : int
    }
    class Prato {
        -nome : String
        -categoria : CategoriaPrato
        -descricao : String
    }
    class EnderecoEntrega {
        -rua : String
        -numero : String
        -cidade : String
        -cep : String
        -complemento : String
    }
    class Pagamento {
        -valor : double
        -status : String
        -dataPagamento : Date
        +registrar() void
    }
    class CartaoCredito {
        -numero : String
        -validade : String
        -nomeImpresso : String
    }
    class StatusAssinatura {
        <<enumeration>>
        EM_CRIACAO
        AGUARDANDO_PAGAMENTO
        ATIVA
        ENCERRADA
    }
    class CategoriaPrato {
        <<enumeration>>
        PRINCIPAL
        ACOMPANHAMENTO
        SOBREMESA
    }
    class QuantidadeExcedidaException {
        <<exception>>
        -limite : int
    }

    TelaAssinatura --> AssinaturaController : envia estímulos
    AssinaturaController --> CatalogoAssinantes : usa
    AssinaturaController --> CatalogoPlanos : usa
    AssinaturaController --> Cardapio : usa
    AssinaturaController --> ServicoSMS : usa
    AssinaturaController --> GeradorProtocolo : usa
    AssinaturaController --> OperadoraCartaoCredito : solicita autorização
    AssinaturaController --> RepositorioAssinaturas : persiste
    AssinaturaController --> Assinatura : coordena

    CatalogoAssinantes o-- Assinante : guarda
    CatalogoPlanos o-- PlanoAssinatura : guarda
    Cardapio o-- Prato : disponibiliza

    Assinante "1" *-- "0..*" PreferenciaAlimentar : possui
    Assinante "1" --> "0..*" Assinatura : contrata
    Assinatura "0..*" --> "1" PlanoAssinatura : refere-se a
    Assinatura "1" *-- "1" Pedido : gera
    Assinatura "1" o-- "1" EnderecoEntrega : entrega em
    Assinatura "1" *-- "0..1" Pagamento : gera
    Assinatura --> StatusAssinatura
    Pedido "1" *-- "1..*" ItemPedido : contém
    ItemPedido "0..*" --> "1" Prato : refere-se a
    Prato --> CategoriaPrato
    Pagamento "0..*" --> "1" CartaoCredito : realizado com
    Pagamento "0..*" --> "1" OperadoraCartaoCredito : autorizado por
    Assinatura ..> QuantidadeExcedidaException : lança
```


<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Correspondência UML ↔ Código Java</h1>
<p>Pacote base: <code>br.com.minharefeicao</code> (código em <code>src/br/com/minharefeicao/</code>).</p>
<h2>1. Estímulos do ator → fronteira → controlador</h2>

Tela do protótipo | Método da fronteira (TelaAssinatura) | Estímulo no controlador (AssinaturaController)
-- | -- | --
Tela 1 – Informar celular | telaInformarCelular() | informarCelular(celular)
Tela 2 – Confirmar código SMS (FA1) | telaConfirmarCodigo() | informarCodigo(codigo)
Tela 3 – Escolher plano | telaEscolherPlano() | listarPlanos(), selecionarPlano(idPlano)
Tela 4 – Preferências | telaPreferencias() | informarPreferencias(preferencias)
Tela 5 – Pratos principais (FA2) | telaPratosPrincipais() | listarPratos(PRINCIPAL), selecionarPratos(ids)
Tela 6 – Acompanhamentos e sobremesas | telaAcompanhamentosESobremesas() | selecionarAcompanhamentos(ids), selecionarSobremesas(ids)
Tela 7 – Resumo do pedido | telaResumoPedido() | consultarResumoPedido()
Tela 8 – Endereço | telaEndereco() | informarEndereco(endereco)
Telas 9 e 10 – Pagamento e autorização (FA3) | telaPagamento(valor) | informarDadosPagamento(cartao), cancelarAssinatura()
Tela 11 – Assinatura ativa | telaConfirmacao() | obterResumoConfirmacao()

</body></html><!--EndFragment-->
</body>
</html>


<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Persistência (arquivos CSV)</h1>
<p>Todos os arquivos ficam na pasta <code>data/</code>, em UTF-8, separador <code>;</code> e primeira linha com o cabeçalho. A pasta pode ser trocada com <code>-Ddata.dir=caminho</code>.</p>

Arquivo | Colunas | Quem lê/grava
-- | -- | --
planos.csv | id;tipo;quantidadeRefeicoes;periodicidade;valor | lido por CatalogoPlanos
pratos.csv | id;nome;categoria;descricao;perfis (perfis separados por \|) | lido por Cardapio
assinantes.csv | id;celular;nome;preferencias | CatalogoAssinantes
assinaturas.csv | id;celular;plano;status;protocolo;dataContratacao;previsaoEntrega;endereco;valor;cartao | RepositorioAssinaturas
itens_pedido.csv | idAssinatura;idPrato;prato;categoria;quantidade | RepositorioAssinaturas
protocolo.txt | último número de protocolo gerado | GeradorProtocolo


<ul>
<li>Assinaturas <strong>ativas</strong> e <strong>encerradas</strong> (FA3, quando o assinante desiste) são gravadas em <code>assinaturas.csv</code>.</li>
<li>O cartão de crédito é gravado só com o número mascarado (<code>**** **** **** 1234</code>).</li>
<li>Exemplo de conteúdo gerado: veja <code>demo/saida_exemplo.txt</code> no repositório.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Diagrama de Classes de Domínio — Assinar Plano de Refeições</h1>
<p><strong>Minha Refeição — Modelo de Domínio</strong>
Cenário de Uso: <strong>Assinar Plano de Refeições</strong>. Construído aplicando o método de 10 passos do Material de Apoio (Semana 08) — <em>Método de Construção de Diagrama de Classes de Domínio</em> (BLAHA &amp; RUMBAUGH, 2006; BOOCH, 2007) — a partir do texto do Fluxo Principal do cenário de uso.</p>
<hr>
<h2>Passos 1–3 · Leitura do cenário e substantivos candidatos a classe</h2>
<p>Substantivos grifados no texto do Fluxo Principal (passos 1 a 32 do cenário "Assinar Plano de Refeições"), listados como candidatos iniciais a classe:</p>
<p>Assinante · Sistema · celular · código de confirmação · planos de assinatura · quantidade de refeições · periodicidade de entrega · valor · preferências alimentares · pratos principais · cardápio · acompanhamentos · sobremesas · pedido · composição do pedido · endereço de entrega · status da assinatura · assinatura · pagamento · dados do cartão de crédito · autorização do pagamento · Operadora de Cartão de Crédito · protocolo · mensagem de confirmação · previsão da primeira entrega</p>
<hr>
<h2>Passo 4 · Eliminação, agrupamento e refinamento</h2>

Substantivo | Decisão | Justificativa
-- | -- | --
Sistema | ❌ Descartado | Representa o próprio software (ator/fronteira), não é um conceito do domínio de negócio.
código de confirmação | ❌ Descartado | Detalhe do mecanismo de autenticação (implementação), não é um conceito persistente do domínio.
composição do pedido | ❌ Descartado (redundante) | Mesmo conceito de "Pedido" — não é uma classe separada.
status da assinatura | ❌ Descartado (vira atributo) | É uma propriedade de Assinatura, não uma classe própria.
autorização do pagamento | ❌ Descartado (vira atributo) | É uma propriedade (status) de Pagamento.
mensagem de confirmação | ❌ Descartado | É uma saída/apresentação do sistema, não uma entidade persistente do domínio.
previsão da primeira entrega | ❌ Descartado (vira atributo) | O cenário não detalha um fluxo próprio de gestão de entregas recorrentes; tratado como atributo de Assinatura.
pratos principais, acompanhamentos, sobremesas | 🔀 Agrupados | Mesmo conceito — "Prato" — diferenciado apenas pelo atributo categoria.
quantidade de refeições, periodicidade de entrega, valor | 🔀 Viram atributos | Qualificam a classe PlanoAssinatura.
dados do cartão de crédito | 🔀 Especificado | Vago no texto; especificado como classe CartaoCredito (número, validade, nome).
Assinante, planos de assinatura, preferências alimentares, cardápio, pedido, endereço de entrega, assinatura, pagamento, Operadora de Cartão de Crédito, protocolo | ✅ Mantidos | Conceitos relevantes do domínio, com identidade e significado de negócio próprios.


<hr>
<h2>Passo 10 · Modelo refinado — Diagrama de Classes de Domínio</h2>
<p>Legenda: <code>——</code> associação simples · <code>◇——</code> agregação · <code>◆——</code> composição · <code>&lt;&lt;classe associativa&gt;&gt;</code> atributos próprios da associação.</p>
<pre><code class="language-mermaid">classDiagram
    direction LR

    class Assinante {
        +celular
        +nome
    }

    class PreferenciaAlimentar {
        +tipo
    }

    class PlanoAssinatura {
        +tipo
        +quantidadeRefeicoes
        +periodicidade
        +valor
    }

    class Assinatura {
        +status
        +numeroProtocolo
        +dataContratacao
        +previsaoPrimeiraEntrega
    }

    class Pedido {
        +status
        +dataCriacao
    }

    class ItemPedido {
        &lt;&lt;classe associativa&gt;&gt;
        +quantidade
    }

    class Prato {
        +nome
        +categoria
        +descricao
    }

    class Cardapio {
        +semanaVigencia
    }

    class EnderecoEntrega {
        +rua
        +numero
        +cidade
        +cep
        +complemento
    }

    class Pagamento {
        +valor
        +status
        +dataPagamento
    }

    class CartaoCredito {
        +numero
        +validade
        +nomeImpresso
    }

    class OperadoraCartaoCredito {
        +nome
    }

    Assinante "1" --&gt; "0..*" Assinatura : contrata
    Assinante "1" *-- "0..*" PreferenciaAlimentar : possui
    Assinatura "0..*" --&gt; "1" PlanoAssinatura : refere-se a
    Assinatura "1" *-- "1" Pedido : gera
    Assinatura "1" o-- "1" EnderecoEntrega : entrega em
    Assinatura "1" *-- "0..1" Pagamento : gera
    Pedido "1" *-- "1..*" ItemPedido : contém
    ItemPedido "0..*" --&gt; "1" Prato : refere-se a
    Cardapio "1" o-- "0..*" Prato : disponibiliza
    Pagamento "0..*" --&gt; "1" CartaoCredito : realizado com
    Pagamento "0..*" --&gt; "1" OperadoraCartaoCredito : autorizado por
</code></pre>
<hr>
<p><em>Método aplicado: Material de Apoio — Semana 08 — Método de Construção de Diagrama de Classes de Domínio (BLAHA &amp; RUMBAUGH, 2006; BOOCH, 2007), Disciplina de Projeto de Software.</em></p></body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Diagramas de Sequência e de Classes de Projeto — Assinar Plano de Refeições</h1>
<p><strong>Projeto:</strong> Minha Refeição — Serviço de Assinatura de Marmitas<br>
<strong>Cenário de Uso:</strong> Assinar Plano de Refeições<br>
<strong>Ator principal:</strong> Assinante · <strong>Ator secundário:</strong> Operadora de Cartão de Crédito</p>
<p>Os diagramas abaixo correspondem ao Fluxo Principal e aos Fluxos Alternativos (FA1, FA2, FA3) do cenário de uso e às telas do protótipo (Telas 1 a 11).</p>
<hr>
<h2>1. Estímulos do Ator (eventos de sistema)</h2>
<p>Cada ação do Assinante que o sistema precisa responder vira uma mensagem enviada ao <strong>Controlador</strong> (<code>AssinaturaController</code>), que coordena a resposta entre os demais objetos.</p>

# | Passos do cenário | Tela do protótipo | Estímulo do Ator (mensagem ao sistema) | Resposta do sistema
-- | -- | -- | -- | --
1 | 1-2 | Tela 1 | informarCelular(celular) | Envia código por SMS
2 | 3-4 | Tela 2 | informarCodigo(codigo) | Valida o código
3 | 5-6 | Tela 3 | selecionarPlano(idPlano) | Lista planos e armazena o plano escolhido
4 | 7-9 | Tela 4 | informarPreferencias(preferencias) | Armazena preferências
5 | 10-12 | Tela 5 | selecionarPratos(idsPratos) | Lista pratos filtrados e adiciona ao pedido
6 | 13-18 | Tela 6 | selecionarAcompanhamentos(ids) e selecionarSobremesas(ids) | Adiciona ao pedido
7 | 19 | Tela 7 | consultarResumoPedido() | Apresenta composição do pedido
8 | 20-22 | Tela 8 | informarEndereco(endereco) | Armazena endereço e muda status para Aguardando Pagamento
9 | 23-32 | Telas 9-11 | informarDadosPagamento(cartao) | Autoriza pagamento, ativa assinatura, gera protocolo e confirma

</body></html><!--EndFragment-->
</body>
</html>

