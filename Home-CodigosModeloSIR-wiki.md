Welcome to the CodigosModeloSIR wiki!

Plotando graficos do modelo SIR com Método dos elementos finitos

import numpy as np
import matplotlib.pyplot as plt
from scipy.sparse import lil_matrix, eye
from scipy.sparse.linalg import spsolve

# Parâmetros do modelo
taxa_transmissao = 0.3
taxa_recuperacao = 0.1
populacao_total = 10000
num_dias = 100
num_elementos = 10

# Tamanho do domínio
dominio_tamanho = 10.0
elemento_tamanho = dominio_tamanho / num_elementos

# Número inicial de infectados
infectados_iniciais = np.zeros((num_elementos, num_elementos))
infectados_iniciais[3, 3] = 10

# Criação da matriz de conectividade
def create_connectivity_matrix(size):
    num_nodes = size * size
    connectivity = np.zeros((num_nodes, num_nodes), dtype=int)

    for i in range(size):
        for j in range(size):
            node_idx = i * size + j
            neighbors = []

            if i > 0:
                neighbors.append((i - 1) * size + j)
            if i < size - 1:
                neighbors.append((i + 1) * size + j)
            if j > 0:
                neighbors.append(i * size + (j - 1))
            if j < size - 1:
                neighbors.append(i * size + (j + 1))

            connectivity[node_idx, neighbors] = 1

    return connectivity

connectivity_matrix = create_connectivity_matrix(num_elementos)

# Simulação usando Método dos Elementos Finitos
resultados = np.zeros((num_dias + 1, num_elementos, num_elementos))
resultados[0] = infectados_iniciais

for dia in range(1, num_dias + 1):
    for i in range(num_elementos):
        for j in range(num_elementos):
            node_idx = i * num_elementos + j
            num_infectados_vizinhos = np.sum(connectivity_matrix[node_idx] * resultados[dia - 1])
            novos_infectados = taxa_transmissao * num_infectados_vizinhos - taxa_recuperacao * resultados[dia - 1, i, j]
            resultados[dia, i, j] = resultados[dia - 1, i, j] + novos_infectados

# Plot dos gráficos
plt.figure(figsize=(12, 6))

for dia in range(num_dias + 1):
    plt.subplot(1, num_dias + 1, dia + 1)
    plt.imshow(resultados[dia], cmap="Reds", vmin=0, vmax=np.max(resultados))
    plt.title(f"Dia {dia}")
    plt.colorbar()

plt.tight_layout()
plt.show()
