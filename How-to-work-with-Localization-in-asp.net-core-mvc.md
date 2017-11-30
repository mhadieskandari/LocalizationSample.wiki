How to work with Localization in asp.net core mvc

first : you must be write some configuration in startup.cs
some code like this in ConfigureServices method:

    public void ConfigureServices(IServiceCollection services)
        {
            //Dependency Injection for localization
            services.AddLocalization(options => options.ResourcesPath = "Resources"); 
            services.AddMvc().AddViewLocalization(LanguageViewLocationExpanderFormat.Suffix)
            .AddDataAnnotationsLocalization(options => {
             options.DataAnnotationLocalizerProvider = (type, factory) => factory.Create(typeof(SharedResource));
            });
        }

   and some code like this in Configure method :

    public void Configure(IApplicationBuilder app, IHostingEnvironment env)
        {
            //add culture that you want
            var supportedCultures = new[]
            {
                new CultureInfo("en-US"),
                new CultureInfo("fa-IR")
            };
            //set DefalutCulture
            app.UseRequestLocalization(new RequestLocalizationOptions
            {
                DefaultRequestCulture = new RequestCulture("en-US"),
                // Formatting numbers, dates, etc.
                SupportedCultures = supportedCultures,
                // UI strings that we have localized.
                SupportedUICultures = supportedCultures
            }); 
        }
