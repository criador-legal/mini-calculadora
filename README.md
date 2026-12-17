conversa = int(input("Você quer 1.somar 2.subtrair 3.multiplicar 4.dividir / Responda com números: "))

if conversa == 1:
    conv = int(input("Qual número você quer colocar antes do sinal de adição? "))
    ersa = int(input("Qual número você quer colocar depois do sinal de adição? "))
    soma = conv + ersa
    print(f"O resultado é: {soma}")

elif conversa == 2:
    cnes = int(input("Qual número você quer colocar antes do sinal de subtração? "))
    ovra = int(input("Qual número você quer colocar depois do sinal de subtração? "))
    subtrair = cnes - ovra
    print(f"O resultado é: {subtrair}")

elif conversa == 3:
    asre = int(input("Qual número você quer colocar antes do sinal de multiplicação? "))
    vnoc = int(input("Qual número você quer colocar depois do sinal de multiplicação? "))
    multiplicar = asre * vnoc
    print(f"O resultado é: {multiplicar}")

elif conversa == 4:
    arvo = int(input("Qual número você quer colocar antes do sinal de divisão? "))
    seno = int(input("Qual número você quer colocar depois do sinal de divisão? "))
    if seno == 0:
        print("Não é possível dividir por zero!")
    else:
        dividir = arvo / seno
        print(f"O resultado é: {dividir}")

else:
    print("Opção inválida! Digite um número de 1 a 4.")
