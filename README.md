# 📱 Calculadora de IMC — Android App


## 📋 Descrição

Aplicativo Android desenvolvido em **Java** para calcular o **Índice de Massa Corporal (IMC)** do usuário. O app é composto por duas telas (Activities): uma tela principal para entrada de dados e uma tela de resultado com a classificação detalhada do IMC.

---

## 🚀 Funcionalidades

- ✅ Entrada de **Nome**, **Peso (kg)** e **Altura (m)**
- ✅ Cálculo do IMC pela fórmula: `IMC = peso / (altura × altura)`
- ✅ Classificação automática do resultado
- ✅ Exibição de mensagem motivacional personalizada por categoria
- ✅ Validação dos campos antes do cálculo
- ✅ Botão **Limpar** para resetar os campos
- ✅ Botão **Voltar** para retornar à tela inicial
- ✅ Passagem de dados entre telas via **Intent**

---

## 📊 Tabela de Classificação do IMC

| IMC (kg/m²)       | Classificação         |
|-------------------|-----------------------|
| Abaixo de 18,5    | Abaixo do peso        |
| 18,5 — 24,9       | Peso normal           |
| 25,0 — 29,9       | Sobrepeso             |
| 30,0 — 34,9       | Obesidade Grau I      |
| 35,0 — 39,9       | Obesidade Grau II     |
| Acima de 40,0     | Obesidade Grau III    |

---

## 🖥️ Telas do Aplicativo

### Tela 1 — Principal (`MainActivity`)
- Campo de texto para **Nome**
- Campo numérico para **Peso** (em kg)
- Campo numérico para **Altura** (em metros)
- Botão **Calcular** → navega para a tela de resultado via `Intent`
- Botão **Limpar** → apaga todos os campos

### Tela 2 — Resultado (`ResultadoActivity`)
- Exibe o **Nome** do usuário
- Exibe **Peso** e **Altura** informados
- Exibe o **valor do IMC** calculado (com 2 casas decimais)
- Exibe a **Classificação** correspondente
- Exibe uma **mensagem positiva/motivacional**
- Botão **Voltar** → encerra a Activity e retorna à tela principal

---

## 🧮 Lógica de Cálculo

```java
double imc = peso / (altura * altura);
```

A classificação e a mensagem são determinadas por blocos condicionais com base no valor calculado do IMC.

---

## 📁 Estrutura do Projeto

```
IMCApp/
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── java/com/seu/pacote/
│   │       │   ├── MainActivity.java
│   │       │   └── ResultadoActivity.java
│   │       ├── res/
│   │       │   ├── layout/
│   │       │   │   ├── activity_main.xml
│   │       │   │   └── activity_resultado.xml
│   │       │   └── values/
│   │       │       ├── strings.xml
│   │       │       └── colors.xml
│   │       └── AndroidManifest.xml
├── IMCApp.apk
└── README.md
```

---

## 📦 Como Executar o Projeto

### ▶️ Via Android Studio
1. Extraia o arquivo `.zip` do projeto
2. Abra o **Android Studio**
3. Selecione **"Open an Existing Project"**
4. Navegue até a pasta extraída e clique em **OK**
5. Aguarde a sincronização do Gradle
6. Conecte um dispositivo Android ou inicie um emulador
7. Clique em **Run ▶️**

### 📲 Via APK (instalação direta)
1. Transfira o arquivo `IMCApp.apk` para o dispositivo Android
2. No dispositivo, acesse **Configurações → Segurança**
3. Habilite **"Fontes desconhecidas"** (ou **"Instalar apps desconhecidos"**)
4. Localize o APK no gerenciador de arquivos e instale

> ⚠️ **Requisitos mínimos:** Android 5.0 (API 21) ou superior

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia        | Versão / Detalhe          |
|-------------------|---------------------------|
| Linguagem         | Java                      |
| IDE               | Android Studio            |
| Min SDK           | API 21 (Android 5.0)      |
| Target SDK        | API 34 (Android 14)       |
| Build Tool        | Gradle                    |
| Comunicação       | Intent (entre Activities) |

---

## 📄 Licença

Este projeto foi desenvolvido para fins acadêmicos.
