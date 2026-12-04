# 🐾 AdoptPetCatalog (Java)

Catálogo de animais para adoção (cães e gatos) feito em **Java**, com **dois modos de uso**: um menu no console e uma **interface gráfica em Swing**. As duas interfaces usam a mesma camada de serviço, então a regra de negócio fica em um só lugar.

> Este projeto é a evolução em Java do [Pet-Shop-Catalog](https://github.com/DanielBila/Pet-Shop-Catalog), feito originalmente em C#.

![Interface gráfica do AdoptPetCatalog](docs/screenshot-gui.png)

## ✨ Funcionalidades

- Cadastro de **cães** e **gatos** com nome, idade, sexo e raça
- Idade informada no formato `anos.meses` (ex.: `0.5` = 5 meses, `1.2` = 1 ano e 2 meses) e exibida por extenso
- Data de cadastro registrada automaticamente
- Listagem em tabela, remoção do animal selecionado e contador de total cadastrado
- Validação dos campos com mensagens de erro amigáveis
- Modo console com menu interativo

## 🚀 Como executar

Pré-requisito: **JDK 17** ou superior.

### Pelo terminal (na raiz do projeto)

```bash
git clone https://github.com/DanielBila/AdoptPetCatalog_Java.git
cd AdoptPetCatalog_Java
javac -d bin $(find src -name "*.java")

# Interface gráfica
java -cp bin petshopcatalog.gui.AppGUI

# Modo console
java -cp bin petshopcatalog.Program
```

### Pelo Eclipse

Importe a pasta como projeto existente (*File → Import → Existing Projects into Workspace*) e execute como *Java Application*:

- `petshopcatalog.gui.AppGUI` → interface gráfica
- `petshopcatalog.Program` → modo console

### Exemplo no console

```
TotalList - 1
Add Animal - 2
Remove Animal - 3
Exit - 9

Type   Name  Age Sex Race
Dog - Thor, 3 anos e 2 meses, M, Labrador
```

## 🏗️ Estrutura

```
src/petshopcatalog/
├── entities/
│   ├── Animal.java           # Interface comum
│   ├── Dog.java              # Cão
│   └── Cat.java              # Gato
├── service/
│   ├── AnimalCatalog.java    # Regras: criar, validar, listar e remover animais
│   └── Connection.java       # Interação pelo console
├── util/
│   └── AgeUtils.java         # Conversão "anos.meses" ↔ Period
├── gui/
│   ├── AppGUI.java           # Ponto de entrada da interface gráfica
│   ├── MainWindow.java       # Janela principal (Swing)
│   └── AnimalTableModel.java # Modelo da tabela
└── Program.java              # Ponto de entrada do modo console
```

## 🧠 Conceitos aplicados

- **Interfaces** e **polimorfismo** (`List<Animal>` com cães e gatos)
- **Separação em camadas**: entidades, serviço, utilitários e interface
- **Swing**: `JFrame`, `JTable` com `AbstractTableModel` próprio, formulários e diálogos
- API de datas do Java (`Period`, `LocalDateTime`)
- Validação com exceções

## 🛠️ Tecnologias

- Java 17+
- Swing
- Eclipse IDE

## 👤 Autor

**Daniel Bila** — [GitHub](https://github.com/DanielBila)
