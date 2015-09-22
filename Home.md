@model FL.Class.EightTextClass
@{
    ViewBag.Title = "卜卦";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

<script type="text/javascript">
    var isMobile = false;
    if (navigator.userAgent.match(/Android/i)
              || navigator.userAgent.match(/webOS/i)
              || navigator.userAgent.match(/iPhone/i)
              || navigator.userAgent.match(/iPad/i)
              || navigator.userAgent.match(/iPod/i)
              || navigator.userAgent.match(/BlackBerry/i)
              || navigator.userAgent.match(/Windows Phone/i)) {
        isMobile = true;
    }

    $(function () {

        if(isMobile)
            $('#hfIsMobile').val('1');
        else
            $('#hfIsMobile').val('0');

        $('input[id^="b"]').click(function () {
            var id = $(this).attr('id');
            id = id.substring(1, 2);
            $('input[id^="b"]').hide();
            var num = Math.floor(Math.random() * 4) + 1;
            var filePath = '', iWidth = '', iHeight = '';

            if (isMobile) {
                iWidth = '60px';
                iHeight = '15px';
            } else {
                iWidth = '300px';
                iHeight = '76px';
            }

            if (num == '1') {
                if(isMobile)
                    filePath = '@Url.Content("~/Images/pgm1.jpg")';
                else
                    filePath = '@Url.Content("~/Images/pg1.jpg")';
            }
            else if (num == '2') {
                if (isMobile)
                    filePath = '@Url.Content("~/Images/pgm2.jpg")';
                else
                    filePath = '@Url.Content("~/Images/pg2.jpg")';
            }
            else if (num == '3') {
                if (isMobile)
                    filePath = '@Url.Content("~/Images/pgm3.jpg")';
                else
                    filePath = '@Url.Content("~/Images/pg3.jpg")';
            }
            else if (num == '4') {
                if (isMobile)
                    filePath = '@Url.Content("~/Images/pgm4.jpg")';
                else
                    filePath = '@Url.Content("~/Images/pg4.jpg")';
            }

            $('#divImg' + id).css(
                {
                    'background-image': 'url(' + filePath + ')',
                    'background-repeat': 'no-repeat',
                    'width': iWidth,
                    'height': iHeight
                });
            $('#hfdivImg' + id).val(filePath);

            switch (id) {
                case '1':
                    $('#b2').show();
                    $('#hfYu1').val(num);
                    break;
                case '2':
                    $('#b3').show();
                    $('#hfYu2').val(num);
                    break;
                case '3':
                    $('#b4').show();
                    $('#hfYu3').val(num);
                    break;
                case '4':
                    $('#b5').show();
                    $('#hfYu4').val(num);
                    break;
                case '5':
                    $('#b6').show();
                    $('#hfYu5').val(num);
                    break;
                case '6':
                    $('#b7').show();
                    $('#btnSubmit').show();
                    $('#hfYu6').val(num);
                    break;
                case '7':
                    $('#b1').show();
                    $('#btnSubmit').hide();
                    $('#LabelMainPG, #LabelDetailPG').text('');
                    $('input[id^="hfYu"]').val('');
                    $('div[id^="divImg"]').css({ 'background-image': 'none' });
                    break;
            }
        });
    });
</script>

@using (Html.BeginForm("Index", "PG", new { }, FormMethod.Post, new { @id = "formPost", @class = "form-horizontal", role = "form" }))
{
    <div id="divPanel1" style="height: 500px;">
        <div class="col-lg-12">
            <div class="row container-fluid" style="margin-top: 55px;">
                <h3 class="page-header" style="margin: 0; margin-top: 10px; margin-bottom: 10px;">PG </h3>
                <input type="button" value="初爻" id="b1" class="btn btn-default" />
                <input type="button" value="二爻" id="b2" class="btn btn-default" style="display: none;" />
                <input type="button" value="三爻" id="b3" class="btn btn-default" style="display: none;" />
                <input type="button" value="四爻" id="b4" class="btn btn-default" style="display: none;" />
                <input type="button" value="五爻" id="b5" class="btn btn-default" style="display: none;" />
                <input type="button" value="上爻" id="b6" class="btn btn-default" style="display: none;" />
                <button type="submit" class="btn btn-primary" id="btnSubmit" style="display: none;">送出</button>
                <input type="button" value="重設" id="b7" class="btn btn-default" style="display: none;" />
                <br />
                <br /><br />
               

                

                <table class="table" border="1" style="border-color: black;">
                    <tr>
                        <td style="border-color: black;">化卦:
                            @Html.Label("LabelDetailPG", !string.IsNullOrEmpty(Model.LabelDetailPG) ? "" + Model.LabelDetailPG : string.Empty, new { @id = "LabelDetailPG", @class = "control-label" })
                        </td>
                        <td style="border-color: black; text-align: center;"></td>
                        <td style="border-color: black;">本卦:
                            @Html.Label("LabelMainPG", !string.IsNullOrEmpty(Model.LabelMainPG) ? "" + Model.LabelMainPG : string.Empty, new { @id = "LabelMainPG", @class = "control-label" })
                        </td>
                    </tr>
                    <tr>
                        <td style="border-color: black; text-align: center;">
                            <div id="divImg6_2" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg6_2) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg6_2 + ")" : "none" );background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                            <input type="hidden" id="hfdivImg6_2" name="hfdivImg6_2" value="@(Model.hfdivImg6_2 ?? string.Empty)" />
                            <div id="divImg5_2" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg5_2) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg5_2 + ")" : "none" );background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                            <input type="hidden" id="hfdivImg5_2" name="hfdivImg5_2" value="@(Model.hfdivImg5_2 ?? string.Empty)" />
                            <div id="divImg4_2" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg4_2) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg4_2 + ")" : "none" );background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                            <input type="hidden" id="hfdivImg4_2" name="hfdivImg4_2" value="@(Model.hfdivImg4_2 ?? string.Empty)" />
                            <div id="divImg3_2" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg3_2) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg3_2 + ")" : "none" );background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                            <input type="hidden" id="hfdivImg3_2" name="hfdivImg3_2" value="@(Model.hfdivImg3_2 ?? string.Empty)" />
                            <div id="divImg2_2" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg2_2) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg2_2 + ")" : "none" );background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                            <input type="hidden" id="hfdivImg2_2" name="hfdivImg2_2" value="@(Model.hfdivImg2_2 ?? string.Empty)" />
                            <div id="divImg1_2" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg1_2) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg1_2 + ")" : "none" );background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                            <input type="hidden" id="hfdivImg1_2" name="hfdivImg1_2" value="@(Model.hfdivImg1_2 ?? string.Empty)" />
                        </td>
                        <td style="border-color: black; text-align: center;">

                        </td>
                        <td style="border-color: black; text-align: center;">
                            <div id="divImg6" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg6) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg6 + ")" : "none" );background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                            <input type="hidden" id="hfdivImg6" name="hfdivImg6" value="@(Model.hfdivImg6 ?? string.Empty)" />
                            <div id="divImg5" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg5) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg5 + ")" : "none" );background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                            <input type="hidden" id="hfdivImg5" name="hfdivImg5" value="@(Model.hfdivImg5 ?? string.Empty)" />
                            <div id="divImg4" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg4) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg4 + ")" : "none" );background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                            <input type="hidden" id="hfdivImg4" name="hfdivImg4" value="@(Model.hfdivImg4 ?? string.Empty)" />
                            <div id="divImg3" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg3) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg3 + ")" : "none" );background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                            <input type="hidden" id="hfdivImg3" name="hfdivImg3" value="@(Model.hfdivImg3 ?? string.Empty)" />
                            <div id="divImg2" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg2) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg2 + ")" : "none" );background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                            <input type="hidden" id="hfdivImg2" name="hfdivImg2" value="@(Model.hfdivImg2 ?? string.Empty)" />
                            <div id="divImg1" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg1) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg1 + ")" : "none" );background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                            <input type="hidden" id="hfdivImg1" name="hfdivImg1" value="@(Model.hfdivImg1 ?? string.Empty)" />
                            <div>@(Model.LabelMainNG1 ?? string.Empty)</div>
                        </td>
                    </tr>
                </table>

                <br />
                <input type="hidden" id="hfYu1" name="hfYu1" />
                <br />
                <input type="hidden" id="hfYu2" name="hfYu2" />
                <br />
                <input type="hidden" id="hfYu3" name="hfYu3" />
                <br />
                <input type="hidden" id="hfYu4" name="hfYu4" />
                <br />
                <input type="hidden" id="hfYu5" name="hfYu5" />
                <br />
                <input type="hidden" id="hfYu6" name="hfYu6" />
                <br />
            </div>
        </div>
    </div>
    <input type="hidden" id="hfIsMobile" name="hfIsMobile" />
}
<br /><br /><br /><br /><br /><br /><br /> <br /><br /><br /><br />