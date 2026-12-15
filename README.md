# 🛒 Desconto App — Arquitetura em Camadas e Arquitetura Limpa em Python

Aplicação em **Python** que cria pedidos e calcula descontos de acordo com o tipo de cliente. O objetivo do projeto é mostrar, com um domínio simples, a evolução de um código organizado em **arquitetura em camadas** para uma estrutura baseada em **Arquitetura Limpa (Clean Architecture)**.

O projeto foi desenvolvido na disciplina **Alta Qualidade de Software (AQS)** do curso de Engenharia da Computação do **SENAI CIMATEC**.

---

## 💡 O que a aplicação faz

1. Recebe os dados de um pedido: **cliente**, **valor original** e **tipo de desconto**.
2. Escolhe a regra de desconto correspondente.
3. Calcula o **valor do desconto** e o **valor final**.
4. Salva o pedido em um banco de dados em memória.
5. Lista os pedidos salvos em um formato padronizado.

### Regras de desconto

| Tipo | Desconto |
|------|----------|
| `normal` | 10% |
| `vip` | 20% |
| `premium` | 30% |

Um tipo de desconto inválido gera um `ValueError`.

---

## 🏛️ Arquitetura

### Arquitetura Limpa (`src/app/`)

O código foi separado em camadas com responsabilidades bem definidas. **As dependências apontam sempre para dentro**: as regras de negócio não conhecem banco de dados, apresentação nem a forma de entrada.

```
src/app/
├── entities/            # Regras de negócio puras: Pedido e tipos de Desconto
├── use_cases/           # Casos de uso da aplicação: CriarPedido
├── dtos/                # Objetos de entrada e saída dos casos de uso
├── gateways/            # Contratos (interfaces) de acesso a dados
├── adapters/
│   ├── controllers/     # Recebem a requisição e acionam o caso de uso
│   └── repositories/    # Implementações concretas dos gateways
├── presenters/          # Formatam a saída para quem consome
└── frameworks/
    └── database/        # Detalhes de infraestrutura (banco em memória)
```

### Fluxo de uma requisição

```
main.py
  └─► PedidoController
        └─► CriarPedido (caso de uso)
              ├─► Pedido + IDesconto (entidades)
              └─► IPedidoGateway ──► MemoryPedidoRepository ──► MemoryDatabase
        └─► PedidoPresenter ──► resultado formatado
```

### Arquitetura em camadas (`src/models/` e `src/services/`)

Primeira versão do projeto, com a separação clássica entre **modelos** (`Pedido`, `Desconto`) e **serviços** (`PedidoService`). Ela foi mantida no repositório para comparar as duas abordagens.

---

## 🧱 Boas práticas aplicadas

- **Inversão de Dependência (DIP):** o caso de uso `CriarPedido` depende da interface `IPedidoGateway`, e não do repositório concreto. Trocar o banco em memória por um banco real não exige mudar a regra de negócio.
- **Aberto/Fechado (OCP):** cada tipo de desconto é uma classe que implementa `IDesconto`. Um novo tipo de desconto é adicionado com uma nova classe, sem alterar o `Pedido`.
- **DTOs:** os dados que entram e saem do caso de uso trafegam em objetos próprios, desacoplando as camadas.
- **Separação de responsabilidades:** controller, caso de uso, repositório e presenter têm papéis distintos.
- **Tipagem** com anotações de tipo em todo o código.

---

## ▶️ Como executar

**Pré-requisito:** Python 3.9 ou superior. Não há dependências externas.

```bash
git clone https://github.com/anabsouza-lab/desconto_app1.git
cd desconto_app1
python main.py
```

### Saída esperada

```
Pedidos criados:
{'cliente': 'Cliente A', 'valor_original': 100.0, 'valor_desconto': 10.0, 'valor_final': 90.0, 'tipo_desconto': 'normal'}
{'cliente': 'Cliente B', 'valor_original': 200.0, 'valor_desconto': 60.0, 'valor_final': 140.0, 'tipo_desconto': 'premium'}
{'cliente': 'Cliente C', 'valor_original': 300.0, 'valor_desconto': 60.0, 'valor_final': 240.0, 'tipo_desconto': 'vip'}

Pedidos salvos:
{'cliente': 'Cliente A', 'valor_original': 100.0, 'valor_desconto': 10.0, 'valor_final': 90.0, 'tipo_desconto': 'normal'}
{'cliente': 'Cliente B', 'valor_original': 200.0, 'valor_desconto': 60.0, 'valor_final': 140.0, 'tipo_desconto': 'premium'}
{'cliente': 'Cliente C', 'valor_original': 300.0, 'valor_desconto': 60.0, 'valor_final': 240.0, 'tipo_desconto': 'vip'}
```

---

## 🌿 Fluxo de desenvolvimento

| Branch | Etapa |
|--------|-------|
| `feature/architecture-layers` | Implementação em arquitetura em camadas |
| `feature/clean-architecture` | Reestruturação em Arquitetura Limpa |
| `develop` → `main` | Integração das etapas |

---

## 🛠️ Tecnologias

- **Python** (orientação a objetos, classes abstratas com `abc`, anotações de tipo)
- **Git e GitHub** (branches de feature e integração via `develop`)

---

## 👩‍💻 Autora

**Ana Beatriz Araújo de Souza**, estudante de Engenharia da Computação no SENAI CIMATEC.

[LinkedIn](https://www.linkedin.com/in/ana-beatriz-araujo-de-souza-218603289) · [GitHub](https://github.com/anabsouza-lab)
