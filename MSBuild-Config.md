    <Target Name="BeforeBuild">
        <Version VersionFile="../version.txt" BuildType="Automatic" RevisionType="Increment">
          <Output TaskParameter="Major" PropertyName="Major" />
          <Output TaskParameter="Minor" PropertyName="Minor" />
          <Output TaskParameter="Build" PropertyName="Build" />
          <Output TaskParameter="Revision" PropertyName="Revision" />
        </Version>
        <FileUpdate Files="Properties\AssemblyInfo.cs" Regex="AssemblyVersion\(&quot;(\d+)\.(\d+)\.(\d+)\.(\d+)&quot;\)" ReplacementText="AssemblyVersion(&quot;$(Major).$(Minor).0.0&quot;)" />
        <FileUpdate Files="Properties\AssemblyInfo.cs" Regex="AssemblyFileVersion\(&quot;(\d+)\.(\d+)\.(\d+)\.(\d+)&quot;\)" ReplacementText="AssemblyFileVersion(&quot;$(Major).$(Minor).$(Build).$(Revision)&quot;)" />
      </Target>