# TIVIT---.Net-com-GitHub-Copilot
Validador de Bandeiras de Cartão de Crédito com o GitHub Copilot

def identificar_bandeira(numero_cartao: str) -> str:
    """
    Função para identificar a bandeira de um cartão de crédito
    com base no número informado.
    """

    # Remove espaços e traços
    numero_cartao = numero_cartao.replace(" ", "").replace("-", "")

    if numero_cartao.startswith("4"):
        return "Visa"
    elif numero_cartao.startswith(("51", "52", "53", "54", "55")):
        return "MasterCard"
    elif numero_cartao.startswith(("34", "37")):
        return "American Express"
    elif numero_cartao.startswith("6011") or numero_cartao.startswith("65"):
        return "Discover"
    elif numero_cartao.startswith(("36", "38")):
        return "Diners Club"
    elif numero_cartao.startswith("35"):
        return "JCB"
    else:
        return "Bandeira não identificada"


# Exemplo de uso
cartoes_teste = [
    "4111111111111111",  # Visa
    "5500000000000004",  # MasterCard
    "340000000000009",   # American Express
    "6011000000000004",  # Discover
    "3528000000000007"   # JCB
]
for numero in cartoes_teste: print(f"Cartão: {numero} → Bandeira: {identificar_bandeira(numero)}")
for numero in cartoes_teste:
    print(f"Cartão: {numero} → Bandeira: {identificar_bandeira(numero)}")
