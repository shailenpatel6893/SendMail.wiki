<%@ Page Language="C#" AutoEventWireup="true" CodeFile="Default.aspx.cs" Inherits="_Default" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title>Send E-Mail</title>
    <style type="text/css">
        body {
            font-family: Arial;
            font-size: 10pt;
        }

        text-right {
            text-align: right;
        }
    </style>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js" integrity="sha384-Tc5IQib027qvyjSMfHjOMaLkfuWVxZxUPnCJA7l2mCWNIpG9mGCD8wGNIcPD7Txa" crossorigin="anonymous"></script>
    <script src="https://code.jquery.com/jquery-3.2.1.min.js" integrity="sha256-hwg4gsxgFZhOsEEamdOYGBf13FyQuiTwlAQgxVSNgt4=" crossorigin="anonymous"></script>
    <link href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-BVYiiSIFeK1dGmJRAkycuHAHRg32OmUcww7on3RYdg4Va+PmSTsz/K68vbdEjh4u" crossorigin="anonymous">
</head>
<body>
    <form id="form1" runat="server">
        <div class="container">
            <div class="panel panel-primary">
                <div class="panel-heading">Send Mail with Attachment</div>
                <div class="panel-body">
                    <div>
                        <div class="form-group row">
                            <label for="txtTo" class="col-sm-2 text-right">To : </label>
                            <div class="col-sm-6">
                                <asp:TextBox ID="txtTo" runat="server" CssClass="form-control"></asp:TextBox>
                            </div>
                        </div>
                        <div class="form-group row">
                            <label for="txtSubject" class="col-sm-2 text-right">Subject : </label>
                            <div class="col-sm-6">
                                <asp:TextBox ID="txtSubject" runat="server" CssClass="form-control"></asp:TextBox>
                            </div>
                        </div>
                        <div class="form-group row">
                            <label for="txtBody" class="col-sm-2 text-right">Body : </label>
                            <div class="col-sm-6">
                                <asp:TextBox ID="txtBody" runat="server" TextMode="MultiLine" Height="150" CssClass="form-control"></asp:TextBox>
                            </div>
                        </div>
                        <div class="form-group row">
                            <label for="fuAttachment" class="col-sm-2 text-right">File Attachment : </label>
                            <div class="col-sm-6">
                                <asp:FileUpload ID="fuAttachment" runat="server" CssClass="form-control" AllowMultiple="true"/>
                            </div>
                        </div>
                        <div class="form-group row">
                            <label for="mailType" class="col-sm-2 text-right">Mail Type : </label>
                            <div class="col-sm-6">
                                <asp:RadioButton ID="gmail" runat="server" GroupName="mailType" value="1"/>GMAIL
                                <asp:RadioButton ID="yahoo" runat="server" GroupName="mailType" value="2"/>YAHOO
                                <asp:RadioButton ID="outlook" runat="server" GroupName="mailType" value="3" Checked="true"/>OUTLOOK
                            </div>
                        </div>
                        <div class="form-group row">
                            <label for="txtEmail" class="col-sm-2 text-right">Gmail Email ID : </label>
                            <div class="col-sm-6">
                                <asp:TextBox ID="txtEmail" runat="server" CssClass="form-control"></asp:TextBox>
                            </div>
                        </div>
                        <div class="form-group row">
                            <label for="txtPassword" class="col-sm-2 text-right">Gmail Password : </label>
                            <div class="col-sm-6">
                                <asp:TextBox ID="txtPassword" runat="server" TextMode="Password" CssClass="form-control"></asp:TextBox>
                            </div>
                        </div>
                        <div class="form-group row">
                            <div class="col-sm-offset-2 col-sm-12">
                                <asp:Button Text="Send" OnClick="SendEmail" runat="server" class="btn btn-primary btn-raised" />
                                <input type="button" class="btn btn-default" id="btnClear" value="Clear" onclick="clearDetails();" />
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </form>
</body>
</html>

<script>
    $(function () {
        $('#btnClear').click(function () {
            $('#txtTo').val('');
            $('#txtSubject').val('');
            $('#txtBody').val('');
            $('#fuAttachment').val('');
            $('#txtEmail').val('');
            $('#txtPassword').val('');
        });
    });
</script>