Contribuições de fim de 2020-03 (PullReq #2020-03):

## pegar o IP do Client remoto, apartir de novo parâmetro RemoteIP para eventos de ServerContexts ou ServerEvents
// objetivo
Traz o IP do Client.
Pode ser usado para fazer log, por exemplo.

// uso
Em um evento OnReplyEvent de um Evento de um DWServerEvents, ou OnReplyRequest de um Evento de um DWServerContext:

	wIP := Params.ItemsString['RemoteIP'].asString;

## modificar o (HTML Response) ContentType para retornar ao Client, em ServerEvents (e ServerContexts)
// objetivo
Retornar para o Client outro ContentType para um ServerEvent, diferente de 'application/json'.
Exemplo: ocorreu um erro e é necessário retornar uma string de retorno, com a mensagem de erro ('text/html'), não necessariamente um json.

obs: ServerContexts já têm um parâmetro ContentType com a mesma função, neste caso esta alteração servirá mais se trabalhar com ServerContexts e ServerEvents na mesma aplicação, e quiser padronizar seu código.

// uso
Em um evento OnReplyEvent de um Evento de um DWServerEvents (ou OnReplyRequest de um Evento de um DWServerContext):

	// retornar um novo DWParam com nome 'ContentType'
	var cType: TJSONParam;
	cType                 := TJSONParam.Create(esUtf8);
	cType.ParamName       := 'ContentType';
	cType.ObjectDirection := odOUT;
	cType.ObjectValue     := ovString;
	cType.Value           := 'text/html';
	Params.Add(cType);

## modificar o (HTML Response) Status Code para retornar ao Client, em ServerEvents (e ServerContexts)
// objetivo
Retornar para o Client outro StatusCode para um ServerEvent ou ServerContext, diferente de 200 (de Ok).
Exemplo: ocorreu um erro e é necessário retornar um código de erro, como 500 (de Internal Server Error) ou 503 (de Service Unavailable).

// uso
Em um evento OnReplyEvent de um Evento de um DWServerEvents, ou OnReplyRequest de um Evento de um DWServerContext:

	// retornar um novo DWParam com nome 'StatusCode'
	var cStatusCode: TJSONParam;
	cStatusCode                 := TJSONParam.Create(esUtf8);
    cStatusCode.ParamName       := 'StatusCode';
    cStatusCode.ObjectDirection := odOUT;
    cStatusCode.ObjectValue     := ovInteger;
    cStatusCode.Value           := 503; 	// Service Unavailable
    Params.Add(cStatusCode);
