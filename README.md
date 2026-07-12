# Desafio de Criptografia: Criando um Ransomware com Python

Este projeto foi desenvolvido como parte de um desafio prático da **Core (Digital Innovation One)**, com o objetivo de demonstrar na prática como funciona o processo de criptografia e descriptografia de arquivos utilizando a linguagem Python, simulando o comportamento básico de um Ransomware (apenas para fins educativos).

> [!WARNING]  
> **Aviso de Segurança:** Este código foi criado estritamente para fins educacionais e acadêmicos. O uso deste software ou de suas variações para fins maliciosos é estritamente proibido e contra a lei. Certifique-se de executar este código apenas em ambientes controlados e em arquivos de teste.

---

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** [Python 3](https://www.python.org/)
- **Biblioteca de Criptografia:** [pyaes](https://github.com/ricmoo/pyaes) (Implementação pura em Python do algoritmo AES)
- **Modo de Operação:** CTR (Counter Mode)

---

## 📁 Estrutura do Projeto

O repositório é composto pelos seguintes arquivos principais:

- **[encrypter.py](file:///c:/Users/franc/Downloads/curso_DIO/Desafio_DIO_criacaoRansonware/encrypter.py):** Código responsável por ler um arquivo de texto (`teste.txt`), criptografar seu conteúdo utilizando uma chave pré-definida de 16 bytes via AES CTR, remover o arquivo original e salvar o conteúdo encriptado com a extensão `.ransomwaretroll`.
- **[decrypter.py](file:///c:/Users/franc/Downloads/curso_DIO/Desafio_DIO_criacaoRansonware/decrypter.py):** Código responsável por ler o arquivo criptografado (`teste.txt.ransomwaretroll`), descriptografar seu conteúdo utilizando a mesma chave simétrica de criptografia, remover o arquivo criptografado e restaurar o arquivo original com o conteúdo legível.
- **[teste.txt](file:///c:/Users/franc/Downloads/curso_DIO/Desafio_DIO_criacaoRansonware/teste.txt):** Arquivo de texto simples utilizado como cobaia para testar o funcionamento dos scripts.

---

## 🚀 Como Executar o Desafio

### 1. Pré-requisitos

Certifique-se de ter o Python instalado em seu sistema. Em seguida, instale a biblioteca `pyaes` necessária para o funcionamento do algoritmo de criptografia:

```bash
pip install pyaes
```

### 2. Passo a Passo da Execução

1.  **Criar o arquivo de teste:**
    Crie um arquivo chamado `teste.txt` com qualquer conteúdo (por exemplo: "ola brasil").

2.  **Criptografar o arquivo:**
    Execute o script de criptografia:

    ```bash
    python encrypter.py
    ```

    _O arquivo original `teste.txt` será deletado, e um novo arquivo criptografado chamado `teste.txt.ransomwaretroll` será gerado no mesmo diretório._

3.  **Descriptografar o arquivo:**
    Para recuperar os dados originais, execute o script de descriptografia:
    ```bash
    python decrypter.py
    ```
    _O arquivo criptografado `teste.txt.ransomwaretroll` será removido, e o arquivo original `teste.txt` será restaurado com todo o conteúdo original intacto._

---

## 📸 Demonstração Visual (Passo a Passo)

Para documentar e validar o funcionamento correto dos scripts, abaixo estão as capturas de tela do processo realizado em um ambiente seguro (Kali Linux):

---

### 🔐 Processo de Criptografia

#### 1. Arquivos Iniciais no Diretório
*Listagem dos arquivos antes de iniciar — `decrypter.py`, `encrypter.py` e `teste.txt` presentes:*

![Arquivos iniciais no diretório](imagens/Captura%20de%20tela%202026-07-11%20222825.png)

#### 2. Estrutura do Código de Criptografia (`encrypter.py`)
*Visualização do código fonte do encrypter no editor nano:*

![Código do encrypter.py](imagens/Captura%20de%20tela%202026-07-11%20222841.png)

#### 3. Conteúdo Original do Arquivo de Teste (`teste.txt`)
*Conteúdo legível do arquivo antes da criptografia:*

![Conteúdo original de teste.txt](imagens/Captura%20de%20tela%202026-07-11%20222918.png)

#### 4. Execução da Criptografia e Geração do Arquivo `.ransomwaretroll`
*Execução do `python encrypter.py` — o arquivo original foi substituído pelo arquivo criptografado:*

![Execução da criptografia e resultado](imagens/Captura%20de%20tela%202026-07-11%20222927.png)

#### 5. Conteúdo Criptografado (`teste.txt.ransomwaretroll`)
*Conteúdo ilegível do arquivo após a criptografia AES-CTR:*

![Conteúdo criptografado](imagens/Captura%20de%20tela%202026-07-11%20223004.png)

---

### 🔓 Processo de Descriptografia

#### 6. Execução da Descriptografia e Restauração do Arquivo Original
*Execução do `python decrypter.py` — o arquivo `.ransomwaretroll` foi removido e o `teste.txt` foi restaurado:*

![Execução da descriptografia e restauração](imagens/Captura%20de%20tela%202026-07-11%20223015.png)

#### 7. Conteúdo Restaurado do Arquivo (`teste.txt`)
*Conteúdo original recuperado intacto após a descriptografia:*

![Conteúdo restaurado de teste.txt](imagens/Captura%20de%20tela%202026-07-11%20223051.png)

---

## 📝 Conclusão e Aprendizados

Este desafio proporcionou a compreensão prática de conceitos importantes em Segurança da Informação, como:

- **Criptografia Simétrica:** Utilização da mesma chave secreta para encriptar e desencriptar dados.
- **AES (Advanced Encryption Standard):** Entendimento de um dos algoritmos de criptografia mais seguros e populares do mundo.
- **Modos de Operação (CTR):** Como o modo Counter transforma uma cifra de bloco em uma cifra de fluxo para criptografar fluxos de dados de qualquer tamanho.
