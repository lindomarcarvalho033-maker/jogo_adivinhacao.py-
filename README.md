# jogo_adivinhacao.py-
numero_secreto = 7
tentativas = 5

for tentativa in range(1, tentativas + 1):
    palpite = int(input("Digite um número: "))

    if palpite == numero_secreto:
        print("Parabéns! Você acertou!")
        break

    elif palpite > numero_secreto:
        print("O número secreto é menor.")

    else:
        print("O número secreto é maior.")

    print("Tentativas restantes:", tentativas - tentativa)

else:
    print("Suas tentativas acabaram!")
    print("O número correto era:", numero_secreto)
