# Processador MIPS 8-bit (Single-Cycle)
Este projeto consiste na implementação de um microprocessador de 8 bits baseado na arquitetura MIPS, desenvolvido inteiramente no **Logisim**. O processador é capaz de executar instruções de aritmética, lógica, acesso à memória e desvios condicionais em um único ciclo de clock.

## Integrantes do Grupo
| **NOME** | **RA**|
| :--- | :--- |
| Emanuel Carneiro da Silva | 082230017 |
| João Vitor Maciel Nai | 082230004 |
| José Gabriel de Morais Souza  | 082230001 |

## Vídeo de Apresentação do Projeto
[![YouTube](https://img.shields.io/badge/YouTube-Assista%20o%20Vídeo-red?style=for-the-badge&logo=youtube)](https://youtu.be/35_jnBNKXKA)
---

## 📋 Descrição dos Módulos

O sistema é modularizado para facilitar a compreensão do caminho de dados (*datapath*):

*   **`main`**: Ponto central que conecta a memória ROM (Instruções), RAM (Dados), os sinais de controle e o PC (*Program Counter*), que gerencia o endereço da instrução atual e o incremento para a próxima.
*   **`BancoRegistradores`**: Contém 8 registradores de 8 bits para armazenamento rápido de variáveis.
*   **`ULA` (Unidade Lógica e Aritmética)**: Realiza operações como soma, subtração, multiplicação, divisão e deslocamentos.
*   **`UCon`**: Decodifica o *opcode* da instrução para gerar sinais de controle globais.
*   **`UConULA`**: Decodifica o campo *funct* para definir a operação específica da ULA.

---

## 🚀 Passo a Passo para Execução

### 1. Download dos Arquivos
1.  Faça o download do arquivo `MIPS-Logisim.circ` presente neste repositório. `Arquivos\Processador\MIPS-Logisim.circ`
2.  Faça o download do arquivo binário `software` que contém as instruções de máquina. `Arquivos\Processador\software`

### 2. Abrir no Logisim
1.  Abra o software e vá em `Arquivo > Abrir`.
2.  Selecione o arquivo `MIPS-Logisim.circ`.

### 3. Carregar o Software na Memória
  1.  No circuito `main`, localize o componente de memória **ROM** (Unidade de Instruções).
2.  Clique com o **botão direito** sobre a memória ROM.
3.  Selecione a opção **"Carregar Imagem..."** (Load Image).
4.  Selecione o arquivo binário que você baixou no Passo 1.

### 4. Configurar e Iniciar a Simulação
*   Vá ao menu **Simular > Frequência de pulso** e selecione uma frequência (ex: **4 Hz** ou **8 Hz**).
*   Certifique-se de que a opção **Habilitar Simulação** esteja marcada.
*   Pressione `Ctrl + K` para iniciar o clock.
> Garanta que o pino ***Clear*** está com valor 0;
---

## 🔍 O que observar?

O software realiza o cálculo da **Média Aritmética** de um vetor de 8 números. Para validar o funcionamento:

1.  **Memória RAM**: No final da execução, o endereço **`0x01`** da RAM deve conter o valor **`0x05`**.
2.  **Registradores**: Observe o registrador **R6**, que acumula a soma total (chegando a 40 em decimal) antes de realizar a divisão final.
3.  **Sinais de Controle**: Verifique como a Unidade de Controle ativa os sinais de escrita e leitura conforme a instrução atual.

---

## 🛠️ Especificações de Hardware
| Recurso | Capacidade |
| :--- | :--- |
| **Barramento de Dados** | 8 bits |
| **Banco de Registradores** | 8 unidades (R0 a R7) |
| **Tamanho da Instrução** | 18 bits |
| **Memória de Programa** | ROM de 256 palavras |

---
