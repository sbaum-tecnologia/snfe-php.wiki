# **Criar Nota Fiscal Eletrônica**

Neste exemplo iremos criar uma nova Nota Fiscal Eletrônica.

Caso deseje informar os dados da transportadora crie um array com os dados a seguir:

`$transportadora = [`<br>
	`'Transp_CNPJ_CPF'=>'',`<br>	
	`'Transp_xNome'=>'', `<br>
	`'Transp_IE'=>'',`<br>
	`'Transp_xEnder'=>'',`<br>
	`'Transp_xMun'=>'',`<br>
	`'Transp_UF'=>'',`<br>
	`'Transp_veicTransp_placa'=>'',`<br>
	`'Transp_veicTransp_UF'=>'',`<br>
	`'Transp_veicTransp_RNTC'=>'',`<br>
`];`

No caso de pagamento parcelado com informação dos detalhes das faturas crie um array com os dados abaixo. Para cada fatura será necessário passar um array.
O campo NOME é opcional. Caso seja deixado em branco será usado a sequencia de parcelas iniciando em 1.

`$faturas = [`<br>
	`[`<br>
		`'nome'=>'String com o número da fatura',`<br>
		`'data_vencimento'=>'dd/mm/aaaa',`<br>
		`'valor'=>0.00`<br>
	`],`<br>
        `[`<br>
		`'nome'=>'String com o número da fatura',`<br>
		`'data_vencimento'=>'dd/mm/aaaa',`<br>
		`'valor'=>0.00`<br>
	`]`<br>
`];`

Agora vamos criar as linhas da nota fiscal com os detalhes dos produtos. O array abaixo contém a estrutura que a API espera a receber. São obrigatórios os seguintes campos DESCRIÇÃO, REF, ORIGEM, VALOR_TOTAL, QUANTIDADE, NCM_ID, UM_ID. É esperado um array para cada linha/produto.

`$invoice_lines = [`<br>
	`[`<br>
		`'descricao'=>'Nome do produto(Descrição que irá constar na NFe)',`<br>
		`'ref'=>'Código do Produto',`<br>
		`'ean13'=>'',`<br>
		`'origem'=>'Origem,(0=>Nacional, exceto as indicadas nos códigos 3 a 5,1=>Estrangeira - Importação direta, exceto a indicada no código 6,2=>Estrangeira - Adquirida no mercado interno, exceto a indicada no código 7,3=>Nacional, mercadoria ou bem com Conteúdo de Importação superior a 40% (quarenta por cento),4=>Nacional, cuja produção tenha sido feita em conformidade com os processos produtivos básicos de que tratam o Decreto-Lei nº 288/67, e as Leis nºs 8.248/91, 8.387/91, 10.176/01 e 11 . 4 8 4 / 0 7,5=>Nacional, mercadoria ou bem com Conteúdo de Importação inferior ou igual a 40% (quarenta por cento),6=>Estrangeira - Importação direta, sem similar nacional, constante em lista de Resolução CAMEX,7=>Estrangeira - Adquirida no mercado interno, sem similar nacional, constante em lista de Resolução CAMEX'),`<br>
		`'observacoes'=>'',`<br>
		`'valor_total'=>0.00,`<br>
		`'quantidade'=>0.0000,`<br>
		`'ncm_id'=>'Código NCM/TIPI (somente números)',`<br>
		`'um_id'=>'Unidade de medida (Kg,Un,etc)',`<br>
		`'xPed'=>'',`<br>
		`'nItemPed'=>'',`<br>
	`]`<br>
`];`<br>

Os dados do destinatário do documento fiscal deverão ser enviados em um array com a estrutura abaixo:

`$destinatário = [`<br>
                     `'cnpj_cpf'=>'',`<br>
        `'insc_estadual'=>'',`<br>
        `'nome'=>'',`<br>
        `'tp_fiscal'=>'Tipo Fiscal, Inteiro conforme as opções seguintes(1=>Contribuinte ICMS,2=>Contribuinte isento de Inscrição no cadastro de Contribuintes do ICMS,9=>Não Contribuinte, que pode ou não possuir Inscrição Estadual no Cadastro de Contribuintes do ICMS)',`<br>
        `'logradouro'=>'',`<br>
        `'numero'=>'',`<br>
        `'cep'=>'00000-000',`<br>
        `'complemento'=>'',`<br>
        `'bairro'=>'',`<br>
        `'estado_id'=>'Código IBGE do Estado',`<br>
        `'cidade_id'=>'Código IBGE da Cidade',`<br>
        `'pais_id'=>'Código IBGE do País',`<br>
        `'email'=>'',`<br>
        `'telefone'=>'',`<br>
   `];`


Abaixo temos a estrutura para criar a Nota Fiscal. São obrigatórios os seguintes campos: EMPRESAS_ID, INVOICE_LINES, TP_NF, TP_DOC, SERIE, TP_FRETE, POSICAOFISCAL_ID, TP_IDDEST, TP_FINNFE, TP_INDFINAL, TP_INDPRES, NATOPE, DESTINATARIO, TP_INDPAG.
O campo NUMERO_NF é opcional. Caso seja deixado em branco será gerado número na sequência da Série escolhida. 

`$nfeNova = [`<br>
	`'empresas_id'=>'ID_EMPRESA_NA_API',`<br>
        `'invoice_lines'=>$invoice_lines,`<br>
        `'tp_nf'=>'Tipo da Nota, Inteiro conforme as opções seguintes(0=>Entrada,1=>Saida)',`<br>
        `'tp_doc'=>'Documento Fiscal, Inteiro conforme as opções seguintes (55=>NFe,65=>NFCe)',`<br>
        `'serie'=>'Número da série (1-999)',`<br>
        `'numero_nf'=>'Número da NFe',`<br>
        `'tp_frete'=>'Tipo do Frete, Inteiro conforme as opções seguintes(0=>Por Conta do Emitente - CIF,1=>Por Conta do Destinatário/remetente - FOB, 2=>Por Conta de Terceiros,9=>Sem Frete)',`<br>
        `'posicaofiscal_id=>'ID_POSICAOFISCAL_NA_API',`<br>
        `'observacoes'=>'';`<br>
        `'valor_frete'=>0.00,`<br>
        `'valor_seguro'=>0.00,`<br>
        `'valor_outros'=>0.00,`<br>
        `'valor_desconto'=>0.00,`<br>
        `'peso_liquido'=>0.00,`<br>
        `'peso_bruto'=>0.00,`<br>
        `'volume'=>0,`<br>
        `'vol_especie'=>'',`<br>
        `'vol_marca'=>'',`<br>
        `'vol_numero'=>0,`<br>
        `'valor_aprox_tributos'=>0.00,`<br>
        `'tp_idDest' =>'Local de Destino da Operação, Inteiro conforme as opções seguintes(1=>Operação interna,2=>Operação interestadual,3=>Operação com exterior)',`<br>
        `'tp_finNFe'=>'Finalidade de Emissão da NF-e, Inteiro conforme as opções seguintes(1=>1-NF-e normal,2=>2-NF-e complementar,3=>3-NF-e de ajuste,4=>4-Devolução)',`<br>
        `'tp_indFinal'=>'Operação com Consumidor Final, Inteiro conforme as opções seguintes(0=>Não,1=>Consumidor Final)',`<br>
        `'tp_indPres'=>'Indicador de Presença do Comprador, Inteiro conforme as opções seguintes (0=>Não se aplica,1=>Operação presencial,2=>Operação não presencial, pela Internet,3=>Operação não presencial, Teleatendimento,4=>NFC-e em operação com entrega a domicílio,9=>Operação não presencial, outros)',`<br>
        `'dhCont'=>'Data e Hora de entrada em contingência',`<br>
        `'xJust'=>'Justificativa de entrada em Contingência',`<br>
        `'natOpe'=>'Natureza da Operação',`<br>
        `'cpr_lines'=>$faturas,`<br>
	`'transportadora'=>$transportadora,`<br>
        `'destinatario'=>$destinatario,`<br>
        `'tp_Amb'=>'Identificação do Ambiente, Inteiro conforme as opções seguintes('1'=>'1-Produção','2'=>'2-Homologação')'`,<br>
        `'tp_indPag'=>'Indicador, Inteiro conforme as opções seguintes (NF-e/NFC-e) (0=>Pagamento à Vista,1=>1-Pagamento à Prazo,2=>2-Outros)'`<br>
  `];`

Vamos criar o serviço para a comunicação com a API.

`$ServiceActions = new SNFe\Actions();`

Agora fazemos a chamada do método criarNota() da API passando o array criado:

`$ret =  $ServiceActions->criarNota(['data'=>$nfeNova]);`

Em caso de sucesso o retorno irá trazer um array com o PDF e XML codificados em base64. Em caso de falha trará o motivo.

