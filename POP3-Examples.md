These examples demonstrate libcurl's basic support for listing, retrieving, and deleting emails on a POP3 server.

## Retrieve an email
```realbasic
  Dim c As New cURLClient
  c.Username = "Bob"
  c.Password = "seekrit"
  If c.Get("pop3://pop.example.com/1") Then
    Dim email As String = c.GetDownloadedData
    MsgBox("Email retrieved successfully.")
  Else
    MsgBox("Error: " + Str(c.LastError))
  End If
```

## Retrieve an email's headers only
```realbasic
  Dim c As New cURLClient
  c.Username = "Bob"
  c.Password = "seekrit"
  Call c.SetRequestMethod("TOP 1 0")
  If c.Get("pop3://pop.example.com") Then
    Dim emailheader As String = c.GetDownloadedData
    MsgBox("Email headers retrieved successfully.")
  Else
    MsgBox("Error: " + Str(c.LastError))
  End If
```

## List emails in a mailbox
```realbasic
  Dim c As New cURLClient
  c.Username = "Bob"
  c.Password = "seekrit"
  If c.Get("pop3://pop.example.com/") Then
    MsgBox("Mailbox enumerated successfully.")
  Else
    MsgBox("Error: " + Str(c.LastError))
  End If
```

## Delete an email from the server
```realbasic
  Dim c As New cURLClient
  c.Username = "Bob"
  c.Password = "seekrit"
  Call c.SetRequestMethod("DELE")
  If c.Head("pop3://pop.example.com/1") Then
    MsgBox("Message deleted successfully.")
  Else
    MsgBox("Error: " + Str(c.LastError))
  End If
```

## POP3 `NOOP` (no-operation)
```realbasic
  Dim c As New cURLClient
  c.Username = "Bob"
  c.Password = "seekrit"
  Call c.SetRequestMethod("NOOP")
  If c.Head("pop3://pop.example.com/1") Then
    MsgBox("POP3 no-operation sent successfully.")
  Else
    MsgBox("Error: " + Str(c.LastError))
  End If
```