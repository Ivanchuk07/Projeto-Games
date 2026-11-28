Posicione aqui os arquivos e pastas de código-fonte do projeto. A cada entrega de sprint, será considerado o último commit dentro do prazo. A partir dali, toda e qualquer alteração será considerada na próxima sprint. Apague este arquivo .md ao final do módulo.



//Organizar Classificação==============================================
procedimento Organizar()

var
   i, j, aux: inteiro

inicio

   para i de 1 ate qt faca
      classificacao[i] <- i
   fimpara

   para i de 1 ate qt - 1 faca
      para j de 1 ate qt - i faca

         se pts[classificacao[j]] < pts[classificacao[j+1]] entao

            aux <- classificacao[j]
            classificacao[j] <- classificacao[j+1]
            classificacao[j+1] <- aux

         fimse

      fimpara
   fimpara

   escreval("===== CLASSIFICACAO DO CAMPEONATO =====")

   para i de 1 ate qt faca
      escreva(i, "° Lugar - ", times[classificacao[i]])
      escreva(": ", pts[classificacao[i]], " ")
      escreval("Vitorias: ", vitorias[classificacao[i]])
   fimpara

fimprocedimento
//=======================================================================


//Partidas===============================================================
procedimento IniciarRodada()

var
   i: inteiro

inicio

   se qt > 0 entao

      escreval("===== RODADA ", rodadas, " =====")
      escreval("Pontos recebidos na rodada:")

      para i de 1 ate qt faca
         escreva(times[i], ": ")
         leia(pr[i])

         pts[i] <- pts[i] + pr[i]
      fimpara

      maior <- -1
      vencedor <- 0

      para i de 1 ate qt faca

         se pr[i] > maior entao
            maior <- pr[i]
            vencedor <- i
         fimse

      fimpara

      vitorias[vencedor] <- vitorias[vencedor] + 1

      rodadas <- rodadas + 1

   senao

      escreval("Nenhum time cadastrado!")

   fimse

fimprocedimento
//=======================================================================


//Listar Jogadores=======================================================
procedimento ListarJogadores()

var
   i, opTime: inteiro

inicio

   se qt > 0 entao

      escreval("===== RELATORIO DE TIMES =====")

      para i de 1 ate qt faca

         escreval("Time: ", times[i])

         se qj[i] > 0 entao

            para opTime de 1 ate qj[i] faca
               escreval("  ", opTime, " - ", nomes[i,opTime]," - ", idades[i,opTime], " anos")
            fimpara

         senao

            escreval("  Nenhum jogador cadastrado.")

         fimse

      fimpara

   senao

      escreval("Nenhum time cadastrado!")

   fimse

fimprocedimento
//=======================================================================


//2° Menu Time===========================================================
procedimento menuTime(te: inteiro)

var
   opTime: inteiro

inicio

   se qt > 0 entao

      escreval("Escolha um time:")

      para i de 1 ate qt faca
         escreval(i, " - ", times[i])
      fimpara

      escreva("Digite: ")
      leia(te)

      se (te >= 1) e (te <= qt) entao

         repita

            escreval("===== ", times[te], " =====")
            escreval("1. Cadastrar jogador")
            escreval("2. Ver jogadores")
            escreval("3. Voltar")
            escreva("Digite: ")
            leia(opTime)

            escolha opTime

               caso 1

                  se qj[te] < 5 entao

                     qj[te] <- qj[te] + 1

                     escreva("Nome do jogador: ")
                     leia(nomes[te,qj[te]])

                     escreva("Idade: ")
                     leia(idades[te,qj[te]])

                     escreval("Jogador cadastrado!")

                  senao

                     escreval("Time cheio!")

                  fimse

               caso 2

                  se qj[te] > 0 entao

                     escreval("===== JOGADORES =====")

                     para i de 1 ate qj[te] faca
                        escreval(i, " - ", nomes[te,i]," - ", idades[te,i], " anos")
                     fimpara

                  senao

                     escreval("Nenhum jogador cadastrado.")

                  fimse

               caso 3

                  escreval("Voltando...")

               outrocaso

                  escreval("Opcao invalida!")

            fimescolha

         ate opTime = 3

      senao

         escreval("Time invalido!")

      fimse

   senao

      escreval("Nenhum time cadastrado!")

   fimse

fimprocedimento
//=======================================================================


//3° Menu Inicio=========================================================
procedimento MenuInicio()

var
   opPartida: inteiro

inicio

   repita

      escreval("====== ", nomecampeonato, " ======")
      escreval("")
      escreval("1. Iniciar Rodada ", rodadas)
      escreval("2. Ver Classificacao")
      escreval("3. Relatorio de equipes")
      escreval("4. Voltar")
      escreval("5. Finalizar")
      escreval("======================")
      escreva("Selecione uma opcao: ")
      leia(opPartida)

      escolha opPartida

         caso 1

            IniciarRodada()

         caso 2

            se qt > 0 entao

               Organizar()

            senao

               escreval("Nenhum time cadastrado!")

            fimse

         caso 3

            ListarJogadores()

         caso 4

            escreval("Voltando...")

         caso 5

            MenuFinal()

      fimescolha

   ate (opPartida = 4) ou (finalizar = verdadeiro)

fimprocedimento
//=======================================================================


//Menu Final=============================================================
procedimento MenuFinal()

var
   opFinal: inteiro

inicio

   repita

      escreval("====== ", nomecampeonato, " ======")
      escreval("")
      escreval("1. Classificacao final")
      escreval("2. Relatorio de time")
      escreval("3. Terminar")
      escreval("========================")
      escreva("Selecione uma opcao: ")
      leia(opFinal)

      escolha opFinal

         caso 1

            se qt > 0 entao
               Organizar()
            senao
               escreval("Nenhum time cadastrado!")
            fimse

         caso 2

            ListarJogadores()

         caso 3

            escreval("FIM DO CAMPEONATO")
            finalizar <- verdadeiro

         outrocaso

            escreval("Opcao invalida!")

      fimescolha

   ate (opFinal = 3) ou (finalizar = verdadeiro)

fimprocedimento
//=======================================================================


//Variaveis==============================================================
var

   // qt = Quantidade de times
   // te = Time escolhido
   // qj = Quantidade de jogadores
   // pr = Pontos recebidos na rodada
   // pts = Pontos acumulados

   times: vetor[1..10] de caractere
   nomes: vetor[1..10,1..5] de caractere
   idades: vetor[1..10,1..5] de inteiro

   classificacao: vetor[1..10] de inteiro
   qj: vetor[1..10] de inteiro
   pts: vetor[1..10] de inteiro
   pr: vetor[1..10] de inteiro
   vitorias: vetor[1..10] de inteiro

   i, j, aux, qt, te, rodadas: inteiro
   opMenu, opTime, opPartida, opFinal: inteiro

   nomecampeonato: caractere

   finalizar: logico

   maior, vencedor: inteiro

//=======================================================================


//Inicio=================================================================
Inicio

   qt <- 0
   finalizar <- falso
   rodadas <- 1

   escreva("Digite o nome do campeonato: ")
   leia(nomecampeonato)
   escreval("")

   repita

      escreval("====== ", nomecampeonato, " ======")
      escreval("          MENU          ")
      escreval("1. Cadastrar equipes")
      escreval("2. Cadastrar jogadores")
      escreval("3. Listar jogadores")
      escreval("4. Listar equipes")
      escreval("5. Iniciar Campeonato")
      escreval("6. Sair")
      escreval("========================")
      escreva("Selecione uma opcao: ")
      leia(opMenu)

      escolha opMenu

         caso 1

            se qt < 10 entao

               qt <- qt + 1

               escreva("Nome do time: ")
               leia(times[qt])

               qj[qt] <- 0
               pts[qt] <- 0
               vitorias[qt] <- 0
               classificacao[qt] <- qt

               escreval("Time cadastrado!")

            senao

               escreval("Limite de 10 times atingido!")

            fimse

         caso 2

            menuTime(te)

         caso 3

            ListarJogadores()

         caso 4

            se qt > 0 entao

               para i de 1 ate qt faca
                  escreval("Time n°", i, ": ", times[i])
               fimpara

            senao

               escreval("Nenhum time cadastrado!")

            fimse

         caso 5

            se qt >= 2 entao

               MenuInicio()

            senao

               se qt = 1 entao

                  escreval("1 time cadastrado. Minimo de 2 times para iniciar.")

               senao

                  escreval("Nenhum time cadastrado!")

               fimse

            fimse

         caso 6

            escreval("Saindo do sistema...")

         outrocaso

            escreval("Escolha invalida!")

      fimescolha

   ate (opMenu = 6) ou (finalizar = verdadeiro)

Fimalgoritmo
