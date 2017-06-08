# **Criar Nota Fiscal Eletrônica**

Neste exemplo iremos criar uma nova Nota Fiscal Eletrônica.

Caso deseje informar os dados da transportadora crie um array com os dados a seguir:

`$transportadora = [`<br>
	`'CNPJ_CPF'=>'',`<br>	
	`'xNome'=>'', `<br>
	`'IE'=>'',`<br>
	`'xEnder'=>'',`<br>
	`'xMun'=>'',`<br>
	`'UF'=>'',`<br>
	`'veicTransp_placa'=>'',`<br>
	`'veicTransp_UF'=>'',`<br>
	`'veicTransp_RNTC'=>'',`<br>
`];`

No caso de pagamento parcelado com informação dos detalhes das faturas crie um array com os dados abaixo. Para cada fatura será necessário passar um array.

`$faturas = [`<br>
	`[`<br>
		`'nome'=>'String com o número da fatura',`<br>
		`'data_vencimento'=>'dd/mm/aaaa',`<br>
		`'valor'=>0,00`<br>
	`],`<br>
        `[`<br>
		`'nome'=>'String com o número da fatura',`<br>
		`'data_vencimento'=>'dd/mm/aaaa',`<br>
		`'valor'=>0,00`<br>
	`]`<br>
`];`

Agora vamos criar as linhas da nota fiscal com os detalhes dos produtos. O array abaixo contém a estrutura que a API espera a receber. São obrigatórios os seguintes campos DESCRIÇÃO, REF, ORIGEM, PRICE, QUANTIDADE, NCM_ID, UM_ID. É esperado um array para cada linha/produto.

`$invoice_lines = [`<br>
	`[`<br>
		`'descricao'=>'Nome do produto(Descrição que irá constar na NFe)',`<br>
		`'ref'=>'Código do Produto',`<br>
		`'ean13'=>'',`<br>
		`'origem'=>'Origem,(0=>Nacional, exceto as indicadas nos códigos 3 a 5,1=>Estrangeira - Importação direta, exceto a indicada no código 6,2=>Estrangeira - Adquirida no mercado interno, exceto a indicada no código 7,3=>Nacional, mercadoria ou bem com Conteúdo de Importação superior a 40% (quarenta por cento),4=>Nacional, cuja produção tenha sido feita em conformidade com os processos produtivos básicos de que tratam o Decreto-Lei nº 288/67, e as Leis nºs 8.248/91, 8.387/91, 10.176/01 e 11 . 4 8 4 / 0 7,5=>Nacional, mercadoria ou bem com Conteúdo de Importação inferior ou igual a 40% (quarenta por cento),6=>Estrangeira - Importação direta, sem similar nacional, constante em lista de Resolução CAMEX,7=>Estrangeira - Adquirida no mercado interno, sem similar nacional, constante em lista de Resolução CAMEX'),`<br>
		`'observacoes'=>'',`<br>
		`'price'=>0,00,`<br>
		`'quantidade'=>0,0000,`<br>
		`'ncm_id'=>'Código NCM/TIPI (somente números)',`<br>
		`'um_id'=>'Unidade de medida (Kg,Un,etc)',`<br>
		`'xPed'=>'',`<br>
		`'nItemPed'=>'',`<br>
	`]`<br>
`];`<br>

Abaixo temos a estrutura para criar a Nota Fiscal. São obrigatórios os seguintes campos: EMPRESAS_ID, INVOICE_LINES, TP_NF, TP_DOC, SERIE, TP_FRETE, POSICAOFISCAL_ID, TP_IDDEST, TP_FINNFE, TP_INDFINAL, TP_INDPRES, NATOPE, CNPJ_CPF, NOME, TP_FISCAL, LOGRADOURO, NUMERO, CEP, BAIRRO, ESTADO_ID, CIDADE_ID, PAIS_ID, TP_INDPAG

$nfeNova = [
	'empresas_id',        
        'invoice_lines'=>$invoice_lines,
        'tp_nf'=>'Tipo da Nota, Inteiro conforme as opções seguintes(0=>Entrada,1=>Saida)',
        'tp_doc'=>'Documento Fiscal, Inteiro conforme as opções seguintes (55=>NFe,65=>NFCe)',        
        'serie'=>'ID_SERIE',       
        'tp_frete'=>'Tipo do Frete, Inteiro conforme as opções seguintes(0=>Por Conta do Emitente - CIF,1=>Por Conta do Destinatário/remetente - FOB, 2=>Por Conta de Terceiros,9=>Sem Frete)',        
        'posicaofiscal_id',
        'observacoes';
        'valor_frete',
        'valor_seguro',
        'valor_outros',
        'valor_desconto',
        'peso_liquido',
        'peso_bruto',
        'volume',
        'vol_especie',
        'vol_marca',
        'vol_numero',
        'valor_aprox_tributos',
        'tp_idDest' =>'Local de Destino da Operação,(1=>Operação interna,2=>Operação interestadual,3=>Operação com exterior)', 
        'tp_finNFe'=>'Finalidade de Emissão da NF-e(1=>1-NF-e normal,2=>2-NF-e complementar,3=>3-NF-e de ajuste,4=>4-Devolução)',
        'tp_indFinal'=>'Operação com Consumidor Final(0=>Não,1=>Consumidor Final)',
        'tp_indPres'=>'Indicador de Presença do Comprador (0=>Não se aplica,1=>Operação presencial,2=>Operação não presencial, pela Internet,3=>Operação não presencial, Teleatendimento,4=>NFC-e em operação com entrega a domicílio,9=>Operação não presencial, outros)',
        'dhCont'=>'Data e Hora de entrada em contingência',
        'xJust'=>'Justificativa de entrada em Contingência',
        'natOpe'=>'Natureza da Operação',
        'cpr_lines'=>$faturas,
	'transportadora'=>$transportadora,       
        'cnpj_cpf',
        'insc_estadual',        
        'nome',
        'tp_fiscal'=>'Tipo Fiscal(1=>Contribuinte ICMS,2=>Contribuinte isento de Inscrição no cadastro de Contribuintes do ICMS,9=>Não Contribuinte, que pode ou não possuir Inscrição Estadual no Cadastro de Contribuintes do ICMS)',
        'logradouro',
        'numero',
        'cep',
        'complemento',
        'bairro',
        'estado_id'=>'Código IBGE do Estado',
        'cidade_id'=>'Código IBGE da Cidade',
        'pais_id'=>'Código IBGE do País',
        'email',
        'telefone',
        'tp_indPag'=>'Indicador (NF-e/NFC-e) (0=>Pagamento à Vista,1=>1-Pagamento à Prazo,2=>2-Outros)'
  ];
`

