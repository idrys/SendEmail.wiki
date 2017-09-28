`
using System;
using System.Net;
using System.Net.Mail;


namespace SendEmail
{
    class Program
    {
        static void Main(string[] args)
        {
            try
            {
                String hostName = Dns.GetHostName();
                MailMessage mail = new MailMessage();
                SmtpClient SmtpServer = new SmtpClient("tgs.home.pl");

                mail.From = new MailAddress("slawek@tgs.pl", "Automat TGS");
                mail.To.Add("slawek.witkowski@gmail.com");
                mail.Subject = "Aktualizacja z komputera: " + hostName ;
                mail.Body = "";

                SmtpServer.Port = 587;
                SmtpServer.Credentials = new System.Net.NetworkCredential("slawek@tgs.pl", "pass");
                SmtpServer.EnableSsl = true;

                SmtpServer.Send(mail);
                //MessageBox.Show("mail Send");
            }
            catch (Exception ex)
            {
                //Console.WriteLine(ex.ToString());
                //Console.ReadKey();
                //MessageBox.Show(ex.ToString());
            }
        }

    }
}
`Welcome to the SendEmail wiki!
