
---

## 📱 Documentação do Projeto: DotNetProjetoSmartphonePOO

### 🧩 Visão Geral

Este projeto simula o comportamento de smartphones utilizando conceitos de Programação Orientada a Objetos (POO) em C#. Ele define uma estrutura abstrata para um smartphone e implementa dois modelos específicos: **Nokia** e **iPhone**. O programa principal (`Program.cs`) demonstra a criação e uso dessas classes.

---

### 📦 Estrutura de Classes

#### 1. `Smartphone` (Classe Abstrata)

**Namespace:** `DotNetProjetoSmartphonePOO.models`

**Descrição:**  
Classe base que representa um smartphone genérico. Define propriedades comuns e comportamentos básicos que todo smartphone deve ter.

**Propriedades:**
- `Numero` (pública): número de telefone.
- `Modelo`, `Imei`, `Memoria` (privadas): características técnicas do aparelho.

**Construtor:**
```csharp
public Smartphone(string numero, string modelo, string imei, int memoria)
```
Inicializa os atributos do smartphone.

**Métodos:**
- `Ligar()`: exibe mensagem de ligação.
- `ReceberLigacao()`: exibe mensagem de chamada recebida.
- `InstalarAplicativo(string nomeApp)`: método abstrato que deve ser implementado pelas subclasses.

---

#### 2. `Nokia` (Classe Concreta)

**Namespace:** `DotNetProjetoSmartphonePOO.models`

**Descrição:**  
Representa um smartphone da marca Nokia. Herda de `Smartphone` e implementa o método de instalação de aplicativo.

**Construtor:**
```csharp
public Nokia(string numero, string modelo, string imei, int memoria)
```

**Método sobrescrito:**
```csharp
public override void InstalarAplicativo(string nomeApp)
```
Exibe mensagem personalizada indicando a instalação do aplicativo no Nokia.

---

#### 3. `Iphone` (Classe Concreta)

**Namespace:** `DotNetProjetoSmartphonePOO.models`

**Descrição:**  
Representa um smartphone da marca iPhone. Também herda de `Smartphone` e implementa o método de instalação de aplicativo.

**Construtor:**
```csharp
public Iphone(string numero, string modelo, string imei, int memoria)
```

**Método sobrescrito:**
```csharp
public override void InstalarAplicativo(string nomeApp)
```
Exibe mensagem personalizada indicando a instalação do aplicativo no iPhone.

---

### 🧪 `Program.cs` (Execução Principal)

**Descrição:**  
Simula o uso dos smartphones Nokia e iPhone, demonstrando chamadas aos métodos definidos nas classes.

**Fluxo:**
1. Cria uma instância de `Nokia`.
2. Chama os métodos `Ligar()` e `InstalarAplicativo("Whatsapp")`.
3. Cria uma instância de `Iphone`.
4. Chama os métodos `ReceberLigacao()` e `InstalarAplicativo("Telegram")`.

**Saída esperada no console:**
```
Smartphone Nokia:
Ligando...📲
Instalando o aplicativo Whatsapp no Nokia!!🧩

Smartphone iPhone:
Recebendo ligacao...📱
Instalando o aplicativo Telegram no Iphone!!🧩
```

---

### 🧠 Conceitos Aplicados

- **Herança:** `Nokia` e `Iphone` herdam de `Smartphone`.
- **Encapsulamento:** uso de modificadores de acesso (`private`, `public`) para proteger atributos.
- **Polimorfismo:** método `InstalarAplicativo` é sobrescrito em cada classe concreta.
- **Abstração:** `Smartphone` define uma interface comum para todos os tipos de smartphone.

---

