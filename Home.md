# Contribuições de fim de 2020-03 (PullReq #2020-03):

## pegar o IP do Client remoto, apartir de novo parâmetro RemoteIP para eventos de ServerContexts ou ServerEvents
// objetivo  <br>
Traz o IP do Client.  <br>
Pode ser usado para fazer log, por exemplo.  <br>
<br>
// uso  <br>
Em um evento OnReplyEvent de um Evento de um DWServerEvents, ou OnReplyRequest de um Evento de um DWServerContext:  <br>
> wIP := Params.ItemsString['RemoteIP'].asString;  <br>

## modificar o (HTML Response) ContentType para retornar ao Client, em ServerEvents (e ServerContexts)
// objetivo  <br>
Retornar para o Client outro ContentType para um ServerEvent, diferente de 'application/json'.  <br>
Exemplo: ocorreu um erro e é necessário retornar uma string de retorno, com a mensagem de erro ('text/html'), não necessariamente um json.  <br>
_obs: ServerContexts já têm um parâmetro ContentType com a mesma função, neste caso esta alteração servirá mais se trabalhar com ServerContexts e ServerEvents na mesma aplicação, e quiser padronizar seu código._  <br>

// uso  <br>
Em um evento OnReplyEvent de um Evento de um DWServerEvents (ou OnReplyRequest de um Evento de um DWServerContext):  <br>

> // retornar um novo DWParam com nome 'ContentType'
> var cType: TJSONParam;  <br>
> cType                 := TJSONParam.Create(esUtf8);  <br>
> cType.ParamName       := 'ContentType';  <br>
> cType.ObjectDirection := odOUT;  <br>
> cType.ObjectValue     := ovString;  <br>
> cType.Value           := 'text/html';  <br>
> Params.Add(cType);  <br>

## modificar o (HTML Response) Status Code para retornar ao Client, em ServerEvents (e ServerContexts)
// objetivo  <br>
Retornar para o Client outro StatusCode para um ServerEvent ou ServerContext, diferente de 200 (de Ok).  <br>
Exemplo: ocorreu um erro e é necessário retornar um código de erro, como 500 (de Internal Server Error) ou 503 (de Service Unavailable).  <br>

// uso  <br>
Em um evento OnReplyEvent de um Evento de um DWServerEvents, ou OnReplyRequest de um Evento de um DWServerContext:  <br>

> // retornar um novo DWParam com nome 'StatusCode'
> var cStatusCode: TJSONParam;  <br>
> cStatusCode                 := TJSONParam.Create(esUtf8);  <br>
> cStatusCode.ParamName       := 'StatusCode';  <br>
> cStatusCode.ObjectDirection := odOUT;  <br>
> cStatusCode.ObjectValue     := ovInteger;  <br>
> cStatusCode.Value           := 503; 	// Service Unavailable  <br>
> Params.Add(cStatusCode);  <br>
