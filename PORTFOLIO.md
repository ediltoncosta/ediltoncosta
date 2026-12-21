[← Perfil](README.md)　·　**Português**　·　[English](PORTFOLIO.en.md)

# DataCore · Engenharia e software

Sete exemplos ilustram como abordo problemas de engenharia e saúde. Os números são didáticos e os fluxos são conceituais. Nenhum exemplo utiliza registros de pacientes, obras reais ou dados de clientes.

## Clinical DataCore

**Como diferenciar uma falha de aquisição de uma leitura igual a zero?**

Em um ensaio de bancada, simulo oito segundos de ECG a 250 amostras por segundo. Retiro um segundo inteiro do registro, entre 3 e 4 segundos, e preservo os instantes das amostras restantes.

![Traçado ilustrativo de ECG sintético com interrupção entre 3 e 4 segundos. A cobertura é de 87,5%.](assets/ecg-pt.png)

| Medida | Cálculo | Resultado |
| --- | --- | --- |
| Amostras esperadas | 8 × 250 | 2.000 |
| Amostras presentes | 2.000 − 250 | 1.750 |
| Cobertura | 1.750 ÷ 2.000 × 100 | **87,5%** |

Se o equipamento transmitir 250 zeros, as amostras estarão presentes e a cobertura será de 100%. Por isso, verifico sequências de zeros separadamente. O gráfico mostra uma falha de transmissão simulada. O ensaio não avalia o estado de saúde de uma pessoa e não tem finalidade diagnóstica.

## ObraDataCore

**De onde vieram os metros quadrados de pintura?**

Uma parede de 5,00 m por 3,00 m tem 15,00 m². Para pintar uma face, descontando uma porta de 0,90 m por 2,10 m, restam **13,11 m²**. A um preço fictício de R$ 30,00 por m², o total é **R$ 393,30**. A memória de cálculo mantém as dimensões, o desconto e o preço separados para que o orçamentista possa revisar cada parcela.

## DataCore Care

**Como comparar horários sem prometer uma vaga indisponível?**

Duas unidades oferecem o mesmo exame. Uma informou a agenda às 8h e a outra às 11h. A comparação mostra unidade, horário e momento da última atualização. Antes de confirmar a escolha, o sistema consulta novamente a disponibilidade.

## DataCore Quality

**Como saber se uma manutenção está documentada?**

Uma ordem de serviço informa que a manutenção terminou. O relatório de ensaio ainda está pendente. O histórico distingue a execução do serviço, a entrega do relatório e a revisão pelo responsável. Assim, a equipe consegue localizar o documento que falta antes de encerrar a ordem.

## DataCore DCOS

**Como evitar que um reenvio duplique uma ordem de serviço?**

O aplicativo envia uma solicitação com um identificador. Se a conexão cair antes da resposta, o aplicativo reutiliza esse identificador. A API verifica se a ordem já existe e devolve o mesmo registro.

```mermaid
flowchart TD
  A[Aplicativo envia a solicitação] --> B{A API já registrou o identificador?}
  B -->|Sim| C[Consultar a ordem existente]
  B -->|Não| D[Criar a ordem com identificador único]
  C --> E[Devolver o número da ordem]
  D --> E
```

Uma restrição de unicidade no armazenamento protege contra solicitações simultâneas. O exemplo ilustra um padrão de arquitetura que também uso para discutir integrações.

## Vivat Energy

**Uma queda de tensão foi contínua?**

Um medidor informa 220 V, depois 195 V e, dois minutos mais tarde, 220 V. Sem leituras intermediárias, a duração da queda permanece desconhecida. No gráfico, marco o intervalo sem telemetria para separar o evento observado da falta de medição.

## DataCore Labs

**Como um gêmeo digital pode ajudar a investigar uma variação de tensão?**

Em uma instalação elétrica simulada, o medidor registra 218 V e o gêmeo digital estima 222 V para a mesma carga e o mesmo instante. A diferença de 4 V orienta a investigação. Antes de atribuí-la a uma falha, confiro a sincronização dos relógios, a calibração do sensor e a carga representada no modelo.

Para que outra pessoa possa repetir a comparação, registro separadamente o valor medido, a estimativa e as premissas do modelo.

---

[Voltar ao perfil de Edilton Costa](README.md)　·　[Read in English](PORTFOLIO.en.md)
