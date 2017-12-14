using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;
using System.IO;
using System.Net;
using System.Net.Mail;

public partial class _Default : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {

    }
    protected void SendEmail(object sender, EventArgs e)
    {
        string to = txtTo.Text;
        string from = txtEmail.Text;
        string subject = txtSubject.Text;
        string body = txtBody.Text;
        using (MailMessage mm = new MailMessage(txtEmail.Text, txtTo.Text))
        {
            mm.Subject = txtSubject.Text;
            mm.Body = txtBody.Text;
            //if (fuAttachment.HasFile)
            //{
            //    string FileName = Path.GetFileName(fuAttachment.PostedFile.FileName);
            //    mm.Attachments.Add(new Attachment(fuAttachment.PostedFile.InputStream, FileName));
            //}

            if (fuAttachment.HasFile)
            {
                foreach (HttpPostedFile file in fuAttachment.PostedFiles)
                {
                    string FileName = Path.GetFileName(file.FileName);
                    mm.Attachments.Add(new Attachment(file.InputStream, FileName));
                }

            }

            mm.IsBodyHtml = false;
            SmtpClient smtp = new SmtpClient();

            if(gmail.Checked == true)
            {
                smtp.Host = "smtp.gmail.com";
            }
            else if (yahoo.Checked == true)
            {
                smtp.Host = "smtp.mail.yahoo.com";
            }
            else
            {
                smtp.Host = "smtp.live.com";
            }
            //smtp.Host = "smtp.gmail.com";
            //smtp.Host = "smtp.mail.yahoo.com"; //for yahoo port 25, 587(TLS), 465(SSL)
            //smtp.Host = "smtp.live.com"; //for outlook port 25, 587(TLS)
            smtp.EnableSsl = true;
            NetworkCredential NetworkCred = new NetworkCredential(txtEmail.Text, txtPassword.Text);
            smtp.UseDefaultCredentials = true;
            smtp.Credentials = NetworkCred;
            smtp.Port = 587;
            smtp.Send(mm);
            ClientScript.RegisterStartupScript(GetType(), "alert", "alert('Email sent.');", true);
        }
    }
}