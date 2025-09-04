# Sistema Bancário em Go

Um projeto de sistema bancário desenvolvido em Go utilizando conceitos de orientação a objetos, interfaces e polimorfismo.

## 📋 Sobre o Projeto

Este sistema simula operações bancárias básicas com diferentes tipos de contas (Conta Corrente e Conta Poupança). O projeto demonstra a implementação de conceitos fundamentais da programação orientada a objetos em Go, incluindo:

- Estruturas (structs)
- Métodos
- Interfaces
- Polimorfismo
- Encapsulamento

## 🏗️ Arquitetura

O projeto está organizado em uma arquitetura modular com separação de responsabilidades:

```
go_oo/
├── main.go              # Ponto de entrada da aplicação
├── go.mod              # Gerenciamento de módulos Go
├── clientes/           # Pacote para entidades de clientes
│   └── cliente.go      # Estrutura do titular da conta
└── contas/             # Pacote para tipos de contas bancárias
    ├── contaCorrente.go    # Implementação da Conta Corrente
    └── contaPoupanca.go    # Implementação da Conta Poupança
```

### Componentes Principais

#### 1. **Clientes** (`clientes/cliente.go`)
- **Titular**: Estrutura que representa o dono da conta
  - Nome, CPF e Profissão

#### 2. **Contas** (`contas/`)
- **ContaCorrente**: Conta bancária tradicional
- **ContaPoupanca**: Conta poupança com operação específica

#### 3. **Interface** (`main.go`)
- **verificarConta**: Interface que define o contrato para operações de saque
- Permite polimorfismo entre diferentes tipos de conta

### Funcionalidades Implementadas

- ✅ **Depósito**: Adicionar dinheiro à conta
- ✅ **Saque**: Retirar dinheiro da conta (com validação de saldo)
- ✅ **Transferência**: Mover dinheiro entre contas (apenas Conta Corrente)
- ✅ **Consulta de Saldo**: Verificar saldo atual
- ✅ **Pagamento de Boleto**: Funcionalidade polimórfica usando interface

## 🚀 Como Executar

### Pré-requisitos

- Go 1.21 ou superior instalado
- Git (opcional, para clonar o repositório)

### Instalação e Execução

1. **Clone o repositório** (ou baixe os arquivos):
   ```bash
   git clone https://github.com/SEU_USUARIO/go-banco-oo.git
   cd go-banco-oo
   ```

2. **Execute o projeto**:
   ```bash
   go run main.go
   ```

3. **Ou compile e execute**:
   ```bash
   go build -o banco main.go
   ./banco
   ```

### Saída Esperada

```
40
500
```

**Explicação da saída:**
- `40`: Saldo da conta poupança (depositou 100, pagou boleto de 60)
- `500`: Saldo da conta corrente (depositou 500, tentou pagar boleto de 1000 mas não tinha saldo suficiente)

## 💡 Conceitos Demonstrados

### 1. **Orientação a Objetos**
- Uso de structs para representar entidades
- Métodos associados às structs
- Encapsulamento com campos privados (saldo em minúsculo)

### 2. **Interfaces e Polimorfismo**
```go
type verificarConta interface {
    Sacar(valor float64) string
}
```
- A função `PagarBoleto` aceita qualquer tipo que implemente a interface
- Tanto `ContaCorrente` quanto `ContaPoupanca` implementam o método `Sacar`

### 3. **Organização em Pacotes**
- Separação lógica de responsabilidades
- Reutilização de código
- Facilita manutenção e testes

### 4. **Validações de Negócio**
- Verificação de saldo antes do saque
- Validação de valores positivos para depósitos
- Controle de operações inválidas

## 🔧 Estrutura do Código

### Métodos Principais

**ContaCorrente e ContaPoupanca:**
- `Sacar(valor float64) string`
- `Depositar(valor float64) (string, float64)`
- `ObterSaldo() float64`

**ContaCorrente (adicional):**
- `Tranferir(valor float64, destino *ContaCorrente) bool`

## 📚 Aprendizados

Este projeto é ideal para entender:
- Como implementar OOP em Go
- Uso de interfaces para polimorfismo
- Organização de projetos Go em pacotes
- Boas práticas de encapsulamento
- Validações de regras de negócio

## 🤝 Contribuições

Sinta-se à vontade para contribuir com melhorias, correções ou novas funcionalidades!

## � ️ Tecnologias Utilizadas

- **Go 1.21+**: Linguagem de programação
- **Git**: Controle de versão
- **Módulos Go**: Gerenciamento de dependências

## 📄 Licença

Este projeto é para fins educacionais e de aprendizado.

---

⭐ Se este projeto foi útil para você, considere dar uma estrela no repositório!