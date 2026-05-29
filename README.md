# Projeto COBOL: Cálculo de Bônus

Este repositório contém o código-fonte do programa `REMUNPJ`, desenvolvido em COBOL. O objetivo principal deste projeto foi lidar com a entrada de dados e processamento, mas a jornada de execução teve alguns obstáculos interessantes de ambiente.

## O Desafio no TSO (Mainframe)

Inicialmente, o objetivo era rodar o programa nativamente no ambiente Mainframe usando TSO. Tentei de todas as formas possíveis realizar a execução por lá, mas esbarrei em uma limitação técnica relacionada à interatividade. 

O programa utiliza instruções `ACCEPT` para receber dados do usuário de forma interativa no terminal. No entanto, o ambiente TSO padrão apresenta dificuldades para lidar com pausas interativas de `ACCEPT` combinadas com `DISPLAY` em tempo real sem o uso de ferramentas de tela específicas (como CICS ou rotinas próprias). Isso resultava em um erro de execução onde o terminal travava ou abortava o processo esperando o input de forma incorreta.

Abaixo está o registro do erro que ocorreu no TSO:

![Erro de ACCEPT no TSO]((https://github.com/user-attachments/assets/e2f2cbd6-16fb-4b52-a255-70279b743e5f))

---

## A Solução: GnuCOBOL no Linux (WSL)

Para contornar a limitação do TSO e conseguir validar toda a lógica e os cálculos do programa, decidi compilar e rodar o código localmente utilizando o **GnuCOBOL** no ambiente Ubuntu via WSL. 

No terminal do Linux, os comandos de `ACCEPT` e `DISPLAY` funcionam de interativa, permitindo que o programa rode da maneira como foi idealizado.

Confira abaixo o programa rodando no terminal WSL:

![Execução no WSL usando GnuCOBOL](https://github.com/user-attachments/assets/b3afe44e-9561-4ea7-a6dd-4dad4f51949b)

