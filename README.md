# Desafio de Criptografia: Criando um Ransomware com Python

Este projeto foi desenvolvido como parte de um desafio prático da **Core (Digital Innovation One)**, com o objetivo de demonstrar na prática como funciona o processo de criptografia e descriptografia de arquivos utilizando a linguagem Python, simulando o comportamento básico de um Ransomware (apenas para fins educativos).




## Estrutura do Projeto

O repositório é composto pelos seguintes arquivos principais:

- [encrypter.py] Código responsável por ler um arquivo de texto (`teste.txt`), criptografar seu conteúdo utilizando uma chave pré-definida de 16 bytes via AES CTR, remover o arquivo original e salvar o conteúdo encriptado com a extensão `.ransomwaretroll`.
- [decrypter.py] Código responsável por ler o arquivo criptografado (`teste.txt.ransomwaretroll`), descriptografar seu conteúdo utilizando a mesma chave simétrica de criptografia, remover o arquivo criptografado e restaurar o arquivo original com o conteúdo legível.
- [teste.txt] Arquivo de texto simples utilizado como cobaia para testar o funcionamento dos scripts.

---


### Processo de Criptografia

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

### Processo de Descriptografia

#### 6. Execução da Descriptografia e Restauração do Arquivo Original
*Execução do `python decrypter.py` — o arquivo `.ransomwaretroll` foi removido e o `teste.txt` foi restaurado:*

![Execução da descriptografia e restauração](imagens/Captura%20de%20tela%202026-07-11%20223015.png)

#### 7. Conteúdo Restaurado do Arquivo (`teste.txt`)
*Conteúdo original recuperado intacto após a descriptografia:*

![Conteúdo restaurado de teste.txt](imagens/Captura%20de%20tela%202026-07-11%20223051.png)

---

## Conclusão e Aprendizados

Este desafio proporcionou a compreensão prática de conceitos importantes em Segurança da Informação, como:

- **Criptografia Simétrica:** Utilização da mesma chave secreta para encriptar e desencriptar dados.
- **AES (Advanced Encryption Standard):** Entendimento de um dos algoritmos de criptografia mais seguros e populares do mundo.
- **Modos de Operação (CTR):** Como o modo Counter transforma uma cifra de bloco em uma cifra de fluxo para criptografar fluxos de dados de qualquer tamanho.
