# Gerador-de-Perfil-Automatico
Programa que gera um perfil de usuário aleatório usando a API 'Random User Generator'.
import requests

def gerar_usuario_aleatorio(nacionalidade=None):
    url = "https://randomuser.me/api/"
    
    # Se o usuário informar uma nacionalidade, adiciona como parâmetro da requisição
    params = {}
    if nacionalidade:
        params["nat"] = nacionalidade.lower()
    
    try:
        resposta = requests.get(url, params=params)
        resposta.raise_for_status()
        dados = resposta.json()
        usuario = dados["results"][0]
        
        nome = f"{usuario['name']['first']} {usuario['name']['last']}"
        email = usuario['email']
        pais = usuario['location']['country']
        
        print("\n--- Perfil de Usuário Aleatório ---")
        print(f"Nome  : {nome}")
        print(f"E-mail: {email}")
        print(f"País  : {pais}")
    except requests.RequestException as e:
        print("Erro ao obter dados da API:", e)
    except (KeyError, IndexError) as e:
        print("Resposta da API em formato inesperado:", e)

if __name__ == "__main__":
    print("Exemplos de nacionalidades suportadas:")
    print("US (Estados Unidos), BR (Brasil), FR (França), GB (Reino Unido), DE (Alemanha), ES (Espanha), etc.\n")
    
    nat = input("Digite o código da nacionalidade desejada (ou pressione Enter para aleatório): ").strip()
    gerar_usuario_aleatorio(nat if nat else None)
