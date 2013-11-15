# Overview
Helios uses the Managed Extensibility Framework(MEF) to support plug-in development.  This allows additional capabilities to be added with out have to rebuild / redeploy the entire application.  Your plug-in can expose three types of capabilities to Helios.
1. Displays - Displays can be used to display controls that are part of a profile.
2. Devices - Devices can be used to expose hardware and software to the Helios environment.  These will commonly be used to expose IO Systems like EOS or simulations like DCS A-10C Warthog.
3. Controls - These are interactive controls which can be displayed on screen.  Controls can be used to display simulation state information (Ex: Altitude) or allow input (Ex: Jettison Stores Button).  Often times a control will do both.

# Creating A New Project

# Create Your Plug-in Class

    [Export(typeof(IPlugIn))]
    [ExportMetadata("Id", "GadrocsWorkshop.Saitek")]
    [ExportMetadata("Name", "Saitek Pro Flight PlugIn")]
    [ExportMetadata("Description", "Exposes Saitek Pro Flight Flight Instrument Panels as displays and input devices.")]
    public class SaitekPlugin : IPlugIn
