Esta página ensina a executar programas de linha de comandos previamente compilados em diversos sistemas operativos.

Para os executar é necessário **inserir os seguintes comandos numa janela de terminal no caminho em que se encontra o ficheiro binário.**

Ver página da Wiki ["Instruções para compilar (Go)"](https://github.com/a21989/escolher-numero/wiki/Instru%C3%A7%C3%B5es-para-compilar-(Go)) para obter ajuda na compilação de software escrito em Go.

## Windows

    [nome-do-ficheiro].exe

**Exemplo:**

    escolher-numero-win32-amd64.exe

## Linux

    chmod +x [nome-do-ficheiro]
    ./[nome-do-ficheiro]

A primeira parte (`chmod +x`...) serve para tornar o ficheiro executável, caso contrário pode não ser executado.

**Exemplo:**

    chmod +x escolher-numero-linux-amd64
    ./escolher-numero-linux-amd64