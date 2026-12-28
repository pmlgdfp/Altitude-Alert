# Altitude Alert

Aviso quando um avião está baixo demais.

[English](README.md) · **Português** · [Descarregar](https://github.com/pmlgdfp/Altitude-Alert/releases/latest) · [Manual em PDF](manual/Altitude-Alert-Manual-PT.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Altitude-Alert/total?label=downloads)

![Altitude Alert](images/altitude-alert.png)

## Instalar e usar, em resumo

1. Descarrega [`Altitude-Alert-Quick.exe`](https://github.com/pmlgdfp/Altitude-Alert/releases/latest/download/Altitude-Alert-Quick.exe), fecha o EuroScope e dá-lhe dois cliques. Ele instala tudo sozinho.
2. Abre o EuroScope.
3. Não há nada para ligar: o aviso aparece sozinho quando um voo IFR está baixo demais.

Também há o instalador normal, o `.zip` e os ficheiros soltos: está tudo em [Instalar](#instalar).

## Introdução

### O que é

O **Altitude Alert** liga o MSAW do TopSky. Quando um voo IFR está abaixo da altitude mínima do sítio onde anda, ou vai estar dentro de um minuto, aparece **MSAW** na etiqueta dele.

### Para que serve

- Apanhar a tempo uma descida baixa demais.
- Vetorar com mais segurança perto da serra.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, nos [Releases](https://github.com/pmlgdfp/Altitude-Alert/releases/latest). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`Altitude-Alert-Quick.exe`](https://github.com/pmlgdfp/Altitude-Alert/releases/latest/download/Altitude-Alert-Quick.exe) | Rápido. Dois cliques e fica pronto: encontra o EuroScope, instala e liga. Com mais dois cliques, tira. |
| [`Altitude-Alert-Setup.exe`](https://github.com/pmlgdfp/Altitude-Alert/releases/latest/download/Altitude-Alert-Setup.exe) | Normal. Instalador em que escolhes a pasta. |
| [`Altitude-Alert.zip`](https://github.com/pmlgdfp/Altitude-Alert/releases/latest/download/Altitude-Alert.zip) | Tudo numa pasta, com este manual e as licenças. |
| [`TopSkySettingsLocal-lines.txt`](https://github.com/pmlgdfp/Altitude-Alert/releases/latest/download/TopSkySettingsLocal-lines.txt) | As linhas que ligam o aviso. |

### Rápido

1. Fecha o EuroScope.
2. Dá dois cliques em **Altitude-Alert-Quick.exe** e aceita o pedido de permissão do Windows. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Quando disser **Feito**, abre o EuroScope.

> [!TIP]
> Para tirar, abre outra vez o **Altitude-Alert-Quick.exe** e responde **Sim**. Se a vACC mandar um pacote novo e a ferramenta deixar de aparecer, abre-o também: volta a ligá-la.

### Normal e à mão

1. Fecha o EuroScope.
2. Abre **Altitude-Alert-Setup.exe** e escolhe a pasta do pacote da tua vACC.
3. À mão: cola as linhas do ficheiro no princípio de `TopSkySettingsLocal.txt`, na pasta do TopSky.
4. Abre o EuroScope.

### Tirar

Abre outra vez o **Altitude-Alert-Quick.exe** e responde **Sim**: o aviso volta a ficar desligado.

## No radar

### O aviso no radar

![O aviso no radar](images/altitude-alert-numbered.png)

| N.º | O que é |
|---|---|
| **1** | **MSAW**, a amarelo, por cima do indicativo. |
| **2** | O avião está a 2100 pés e a descer. |
| **3** | Altitude mínima desta zona no mapa: 3000 pés. |

### Quando avisa

| O que se vê | Significado |
|---|---|
| Voos IFR | Abaixo da altitude mínima, agora ou nos próximos 60 segundos. |
| Voos VFR | Não avisa. |
| Aproximação visual | Não avisa depois de a autorizares. |
| Voos que não passam por ti | Não avisa. |

## Passo a passo

### Quando o aviso aparece

1. Dá logo ao piloto uma altitude acima da mínima.
2. O **MSAW** sai sozinho quando o avião volta a subir.

### Desligar por um bocado

1. Na barra do TopSky, abre **STS** > **Safety Nets Status**.
2. Muda o **MSAW** para **Off** e confirma em baixo.

> [!NOTE]
> As altitudes vêm do ficheiro `TopSkyMSAW.txt` da tua vACC. O pacote LPPC já o traz. Sem esse ficheiro não há avisos.

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| Nunca avisa. | Confirma que há um `TopSkyMSAW.txt` na pasta do TopSky e que a etiqueta da tua vACC tem o campo **ALRT** ou **MSAW**. |
| O Windows não deixa abrir o ficheiro. | Botão direito no ficheiro > **Propriedades** > visto em **Desbloquear** > **OK**. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/Altitude-Alert/issues).

## Código

As linhas estão em [`src/Altitude-Alert.recipe`](src/Altitude-Alert.recipe): são as que o instalador junta às definições.

Os instaladores estão em [`installer`](installer) (NSIS). O [`plugon.cpp`](installer/plugon.cpp) é o que liga os plugins nos perfis do EuroScope.

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
