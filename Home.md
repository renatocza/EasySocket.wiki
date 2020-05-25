# Simple Socket is a high capacity event oriented socket handler.


## Usage
***

`
static void Main(string[] args)
{
    AsyncSocket asyncSocket = new AsyncSocket(numTentativas: 2);
    asyncSocket.OnDataArrival += AsyncSocket_OnPrecisaTratarDados;
    asyncSocket.OnDisconnect += AsyncSocket_OnSinalizaDesconexao;

    asyncSocket.StartListening("127.0.0.1", 1733);
}
`
`
private static void AsyncSocket_OnSinalizaDesconexao(object sender, DisconnectionEventArgs e)
{
            Console.WriteLine($"Client {e.SessionID} has disconnected");
            if (e.Exception!=null)
            Console.WriteLine($"Reason: {e.Exception.Message}");
            
               

            var session = sessions.FirstOrDefault(x => x.SessionID == e.SessionID);

            if (session!=null)
            {
                sessions.Remove(session);
            }

        }

        private static void AsyncSocket_OnPrecisaTratarDados(object sender, EasySocket.Helpers.DataArrivalEventArgs e)
        {
            Console.WriteLine($"Received {Encoding.Default.GetString(e.Dados)} from {e.SessionId}");

            if (!sessions.Exists(x => x.SessionID == e.SessionId))
                sessions.Add(e.Session);

        }
`