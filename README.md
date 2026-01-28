# MMI - Multi-Mode Interferometer

## Descrição

Este repositório contém simulações e análises de um **Multiplicador Multi-Modo (MMI - Multi-Mode Interferometer)** usando a plataforma Lumerical. O projeto implementa dois estudos complementares:

- **MMI_FDTD.ipynb**: Simulação usando Finite-Difference Time-Domain (FDTD)
- **MMI_MODE.ipynb**: Análise usando Eigenmode Expansion (EME)

## 📋 Conteúdo do Projeto

### MMI_FDTD.ipynb
Simulação eletromagnética de um dispositivo MMI usando o solver FDTD de alta precisão. Este notebook:
- Define a geometria do dispositivo com guias de onda em silício (Si) sobre óxido de silício (SiO₂)
- Configura parâmetros de simulação (comprimento de onda, tempo de simulação, mesh accuracy)
- Constrói a estrutura completa do MMI com tapers de acoplamento
- Realiza análise em banda larga (1530-1570 nm)
- Gera visualizações do campo eletromagnético e resposta espectral

### MMI_MODE.ipynb
Análise do comportamento dos modos guiados usando simulação EME (Eigenmode Expansion). Este notebook:
- Calcula os modos efetivos da estrutura
- Determina o comprimento de interação do MMI (L_π)
- Define a configuração otimizada de tapers de entrada/saída
- Realiza varredura espectral em banda larga
- Visualiza os padrões de interferência dos modos
- Analisa acoplamento e distribuição de potência

## 🔧 Parametrização

### Dimensões Geométricas
```python
altura = 220 nm          # Altura da guia de onda
espessura = 450 nm       # Espessura da camada SOI
comprimento = 2 μm       # Comprimento das conexões
comprimento_taper = 15 μm # Comprimento dos tapers
espessura_taper = 1.5 μm # Espessura dos tapers
W_m = 7 μm              # Largura do MMI
```

### Materiais
- **Guia de onda**: Si (Silicon) - Palik
- **Substrato**: SiO₂ (Glass) - Palik

### Faixa Espectral
- **Intervalo de comprimento de onda**: 1530 - 1570 nm
- **Comprimento central**: 1550 nm (Banda C)
- **Número de pontos**: 21-100 pontos (dependendo da simulação)

## 📊 Resultados Esperados

Os notebooks geram:
- Gráficos de transmissão espectral
- Mapas de intensidade do campo eletromagnético
- Padrões de interferência multimodal
- Análise de eficiência de acoplamento
- Distribuição de potência entre as saídas

## 🔧 Dependências

- **Lumerical FDTD/MODE** (v2.21)
- **NumPy**: Operações numéricas
- **Matplotlib**: Visualização de dados
- **SciPy**: Constantes físicas e interpolação
- **Pandas**: Manipulação de dados

## 🚀 Como Usar

1. **Configuração do Lumerical**: Certifique-se de que o Lumerical está instalado em `C:\Program Files\Lumerical\v221\`

2. **Executar simulação FDTD**:
   - Abra `MMI_FDTD.ipynb` em Jupyter Notebook
   - Execute as células sequencialmente
   - As simulações executarão em tempo real dentro do Lumerical

3. **Executar análise MODE**:
   - Abra `MMI_MODE.ipynb` em Jupyter Notebook
   - Execute as células sequencialmente
   - Visualize os modos e interferência

## 📝 Estrutura dos Notebooks

Ambos os notebooks seguem uma estrutura similar:

1. **Importações**: Bibliotecas necessárias e API Lumerical
2. **Definição de Parâmetros**: Dimensões, materiais, faixa espectral
3. **Construção da Geometria**: Criação da estrutura MMI
4. **Configuração de Simulação**: Setup do solver (FDTD ou MODE)
5. **Análise**: Cálculos e varreduras espectrais
6. **Visualização**: Gráficos e mapeamento de campos

## 📐 Notas Técnicas

### MMI Multi-Modo
- Comprimento de Interação (L_π): ~58.75 μm
- Ordem de interferência: N = 2, m = N+1 = 3
- Conceito: Múltiplos modos acoplados interferem para dividir potência entre saídas

### Tapers de Acoplamento
Utilizados para acoplar eficientemente entre:
- Guias de onda monomodais (entrada)
- Guia multimodal (MMI)
- Guias de onda monomodais (saída)

## ⚙️ Personalização

Para modificar o design:
- Altere `W_m` para ajustar a largura do MMI
- Modifique `lmbd` para trabalhar em outro comprimento de onda
- Ajuste `comprimento_taper` para otimizar acoplamento
- Altere `altura` e `espessura` para diferentes tecnologias de fotônica

## 📚 Referências

Este projeto implementa simulações de dispositivos MMI em tecnologia silício-on-isolante (SOI), amplamente utilizados em:
- Divisores/combinadores de potência óptica
- Multiplexadores wavelength-division (WDM)
- Interferômetros ópticos integrados
- Processamento de sinais fotônicos

## 📧 Notas

Projeto desenvolvido usando Lumerical FDTD e MODE solvers para análise eletromagnética de componentes fotônicos integrados em silício.

---

**Data de atualização**: Novembro de 2024
